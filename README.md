# Shared Ansible deployment

This repository provides a reusable Gitea Actions workflow and Ansible playbook
for updating a Debian or Ubuntu host and deploying a Compose project.

Consuming repositories call
`home/ansible/.gitea/workflows/deploy.yml@main` from a Gitea workflow job and
provide the target host, checkout path, Git URL, branch, health URLs, and SSH
credentials. The playbook upgrades OS packages, updates the checkout, pulls and
starts Compose services, checks health URLs, attempts rollback on failure, and
prunes unused images after success.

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

For VM, run `helper-scripts/setup-deploy-user.sh
/path/to/gitea-deploy.pub /home/md/<service>` to prepare the deployment
directory for the `deploy` user. The directory must exist and be writable by
`deploy`; the playbook runs Git, Docker Compose, and health checks without
privilege escalation. Only package upgrade and installation tasks use sudo.

Set `rollback_service` to a Compose service name to capture only that service's
container image for rollback. Leave it empty to capture all services in the
Compose project. Containers from other Compose projects on the same host are
not included.
