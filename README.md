# Shared Ansible deployment

This repository provides a reusable Gitea Actions workflow and Ansible playbook
for updating a Debian or Ubuntu host and deploying a Compose project.

Repositories can also call
`home/ansible/.gitea/workflows/patch-os.yml@main` to update the APT cache and
upgrade installed packages without deploying a Compose project. It accepts a
`patch_host` input and connects as `deploy`, using the same SSH secrets as the
deployment workflow. The target needs Python 3 and a `deploy` user with
passwordless sudo access.

For Proxmox community-script LXCs that also need their installed application
updated with `sudo update`, call
`home/ansible/.gitea/workflows/patch-and-update-lxc.yml@main`. It takes a
`patch_host` input, connects as `deploy`, upgrades APT packages, and then runs
`sudo update` on the LXC.

Consuming repositories call
`home/ansible/.gitea/workflows/deploy.yml@main` from a Gitea workflow job and
provide the target host, checkout path, Git URL, branch, health URLs, and SSH
credentials. The playbook upgrades OS packages, updates the checkout, pulls and
starts Compose services, checks health URLs, attempts rollback on failure, and
prunes all unused images (`docker image prune --all`) after success, including
older tagged versions that no container uses.

The deploy repository and health URLs may contain `{HOMELAB_DOMAIN}`. When used,
the playbook reads `HOMELAB_DOMAIN` from `<deploy_path>/.env` and substitutes it
before cloning or checking health. This lets consumers use their own domain
without duplicating it in Gitea variables.

Each consuming repository needs the secrets `SSH_PRIVATE_KEY` and
`DEPLOY_KNOWN_HOSTS`. If the private key is encrypted, also set
`SSH_PRIVATE_KEY_PASSPHRASE`. Pass them to the reusable workflow as
`ssh_private_key`, `deploy_known_hosts`, and (when needed)
`ssh_private_key_passphrase`. Gitea must allow that repository's Actions token
to read this central repository when it is private.

Set `rollback_service` to a Compose service name to capture only that service's
container image for rollback. Leave it empty to capture all services in the
Compose project. Containers from other Compose projects on the same host are
not included.

## Failure notifications
The deploy, `patch-os` and `patch-and-update-lxc` workflows send a message to
an ntfy topic when a run fails. The `ntfy_url` input (the full topic URL) and
the `ntfy_token` secret are required.
