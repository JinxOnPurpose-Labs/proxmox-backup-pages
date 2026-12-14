# Proxmox Backups: public app information

Static homepage and privacy notice for the personal-use **Proxmox Backups** Google OAuth client. This repository contains no backup engine, credentials, archive data or private infrastructure inventory.

- Homepage: https://backups.xanderxx.xyz/
- Privacy policy: https://backups.xanderxx.xyz/privacy/

## Hosting

GitHub Pages publishes the repository root from `main`; `.nojekyll` disables Jekyll processing. `CNAME` binds only `backups.xanderxx.xyz`. No JavaScript, build dependencies, analytics, login forms, external fonts or secret-bearing configuration is needed.

Preview: `python3 -m http.server 8080 --bind 127.0.0.1`, then visit the homepage and `/privacy/`. This is a local static preview, not a backup or OAuth server.

## Maintenance and privacy

Keep the app name, homepage and policy consistent with the approved backup behavior. Describe conditional capabilities honestly: publication is not proof that a connection or daily backup schedule is active. Do not copy operational status, private hostnames, VM inventory, archive manifests, account details or secrets into this public repository. Do not enable broad Google scopes merely to match a tutorial.

Contact the operator using the support email displayed on the Google consent screen. Public issues must not contain credentials, backup files or private data.
