# Security policy

## Supported versions

Only the latest release gets security fixes. Please update to it and check the problem still happens before you report it.

## Reporting a vulnerability

Please **don't open a public issue** for a security problem.

Report it privately through GitHub instead: open the [Security tab](https://github.com/slinky34/hearth-ha/security) and click **Report a vulnerability** (or go straight to <https://github.com/slinky34/hearth-ha/security/advisories/new>). Please include:

- what's affected and what an attacker could do with it
- steps to reproduce, or a proof of concept
- the version you tested, and how you run it (Docker Compose, Portainer, etc.)

Hearth is maintained by one person as a hobby project. There is no bug bounty and no guaranteed response time, but every report is read and answered as soon as possible. Reporters can be credited in the changelog on request.

## Running it safely

- Use Hearth through Home Assistant (Ingress), which puts it behind HA's own login. Only turn on the direct kiosk port (8099) if you need it, always set an `access_key` with it, and never forward that port to the internet.
- Turn on Kiosk mode and set a PIN on wall tablets kids can reach, so rewards and settings need a grown-up.
- The API keys you enter (Immich, Grocy, Bar Assistant) are saved in the add-on's options and included in Home Assistant backups, so keep those backups private.
