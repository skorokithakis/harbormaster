Installation
============

There are two ways to run Harbormaster: In a Docker container, and on the host system.
The Docker container method is preferable, as it's much easier to get started with.


Docker container
----------------

The easiest way to install Harbormaster is to let an LLM agent do it. Tell your agent:

> Read https://harbormaster.readthedocs.io/en/latest/llms.txt and install Harbormaster
> on this server.

That page has the same steps as below, written for an agent.

To do it by hand, you need a "config" directory and a "working" directory:

* Add your `harbormaster.yml` config (plus associated env/secrets files) to a private git
  repository. That repository also holds the `compose.yaml` below that runs Harbormaster
  itself. Add `ssh_private_key` and `.env` to its `.gitignore`.
* On the server, generate an SSH key without a passphrase, and add the public key to the
  repository as a read-only deploy key:
```bash
sudo mkdir -p /srv/harbormaster/main
sudo chown "$USER" /srv/harbormaster
ssh-keygen -t ed25519 -N "" -f /srv/harbormaster/ssh_private_key
cat /srv/harbormaster/ssh_private_key.pub
```
* Clone the repository on the server with that key and its SSH URL (the container has
  no HTTPS credentials, so a private HTTPS remote makes its `git pull` fail), then move
  the key into the checkout. The checkout is your config directory. Harbormaster uses
  this one key for every git operation: pulling the config repository and cloning every
  private app.
```bash
GIT_SSH_COMMAND="ssh -i /srv/harbormaster/ssh_private_key" \
    git clone git@github.com:someuser/harbormaster-config.git /srv/harbormaster/config \
    && mv /srv/harbormaster/ssh_private_key /srv/harbormaster/config/
chmod 600 /srv/harbormaster/config/ssh_private_key
```
* `/srv/harbormaster/main` is where Harbormaster puts all the apps' volumes/data. That is
  your Harbormaster working directory. Its path on the host must not also exist inside
  the container, so do not use `/main` or `/config`.
* Run Harbormaster with this `compose.yaml`, from the config directory, with
  `docker compose up -d`:

```yaml
services:
  harbormaster:
    image: stavros/harbormaster
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - .:/config
      - ../main:/main
```

Harbormaster will now run once, then every ten minutes. Each run pulls your config
repository (from the upstream of the checked-out branch), and runs the apps in the
config. If the pull fails, the run fails and no app is touched. If the config directory
is not a git checkout, or its branch has no upstream, it is not pulled.

On GitHub, a deploy key can be added to only one repository. If your apps are also in
private GitHub repositories, add the public key to a dedicated machine user account that
can read all of them, instead of using deploy keys. Private app URLs in
`harbormaster.yml` must use SSH too (`git@github.com:someuser/myapp.git`).

Harbormaster does not update its own container. To pick up a change to `compose.yaml`,
wait until a run has pulled it into the config directory, then run
`docker compose up -d` there. For a new release, run
`docker compose pull && docker compose up -d`.

If you want to run it immediately at some point, you can use the following command:

```bash
$ docker compose exec harbormaster run-harbormaster
```

Alternatively you can use `stavros/harbormaster:webhook`, which is the same image plus
[webhook](https://github.com/adnanh/webhook), so you can trigger a run over HTTP (for
example from a GitHub, Gitea or Forgejo webhook). To use it, you must publish webhook's
port and set a secret. Change the service in `compose.yaml` to:

```yaml
services:
  harbormaster:
    image: stavros/harbormaster:webhook
    restart: unless-stopped
    ports:
      - 9000:9000
    environment:
      HARBORMASTER_WEBHOOK_SECRET: ${HARBORMASTER_WEBHOOK_SECRET}
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - .:/config
      - ../main:/main
```

and put `HARBORMASTER_WEBHOOK_SECRET=<a secret you generate>` in a `.env` file next to
`compose.yaml` on the server, so the secret is not committed. The port speaks plain
HTTP, so if it must be reachable from the internet, put it behind an HTTPS reverse proxy.

If `HARBORMASTER_WEBHOOK_SECRET` is unset or empty, the image deliberately refuses to
start webhook (it logs why and just runs its scheduled updates), so webhook-triggered
runs only work once you set a secret. The secret authenticates requests in two ways,
both sent to `http://<host>:9000/hooks/run`:

* As a webhook from GitHub, Gitea or Forgejo: point the provider's webhook at that URL
  and put the `HARBORMASTER_WEBHOOK_SECRET` value in the provider's "Secret" field.
  Harbormaster verifies the `X-Hub-Signature-256` header those providers send.
* By hand or from a script, with an `X-Harbormaster-Token` header:

```bash
curl -X POST -H "X-Harbormaster-Token: <your secret>" http://<host>:9000/hooks/run
```

The image comes with the above hook at `/hooks.json`, reading the secret from the
environment. If you need anything different, mount your own JSON file there with the
proper [rules](https://github.com/adnanh/webhook/blob/master/docs/Hook-Rules.md) for
verifying the source; a plain-JSON file works as-is.


System installation
-------------------

To install it on your system, you can use `pipx` (recommended):

```
$ pipx install docker-harbormaster
```

Or `pip` (less recommended):

```
$ pip install docker-harbormaster
```

You also need to make sure you have `git` installed on your system.


### Recommended deployment for a system installation

The recommended way to run Harbormaster is on a timer. You can use systemd, with two
files. Put the Harbormaster configuration YAML in a repository, and clone it somewhere.
Then, use the two files to run Harbormaster in that repository.

**/etc/systemd/system/harbormaster.service**:

```ini
[Unit]
Description=Run the Harbormaster updater
Wants=harbormaster.timer

[Service]
ExecStart=/usr/local/bin/harbormaster run
ExecStartPre=/usr/bin/git pull
WorkingDirectory=<the repository directory>

[Install]
WantedBy=multi-user.target
```

**/etc/systemd/system/harbormaster.timer**:

```ini
[Unit]
Description=Run Harbormaster every few minutes.
Requires=harbormaster.service

[Timer]
Unit=harbormaster.service
OnUnitInactiveSec=5m

[Install]
WantedBy=timers.target
```

Then, run:

```bash
sudo systemctl daemon-reload
sudo systemctl enable harbormaster

# To run Harbormaster immediately:
sudo service harbormaster start

# To check the Harbormaster run logs:
sudo journalctl -fu harbormaster
```

This will run Harbormaster every five minutes, pulling your configuration repository
before the run.


Now that Harbormaster is installed, you can learn [how to use it](configuration).
