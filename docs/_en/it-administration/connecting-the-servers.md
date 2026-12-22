---
title: Connecting the servers
parent: IT administration
nav_order: 5
---

# Connecting the servers after install

Each server works alone after install. To connect them (backup, mail, proxy, certificates) use the
EduWISP Ansible roles from the administrator's PC:
[ansible-eduwisp](https://github.com/EduWISP/ansible-eduwisp),
[ansible-eduwisp-backup](https://github.com/EduWISP/ansible-eduwisp-backup),
[ansible-eduwisp-proxy](https://github.com/EduWISP/ansible-eduwisp-proxy).
Examples use fake data. **Passwords and private keys go in an Ansible vault**, never in clear text
or in a public repository. The Italian page has the full YAML examples.

1. **Backup.** On each School/Family server create `/root/.ssh/eduwisp_backup` (ed25519); add the
   public keys to `eduwisp_bk_clients` (name, address, quota, max_age_hours, key) and apply the
   backup role; then set `eduwisp_backup_repo: ssh://borg@BACKUP:2400/srv/borg/repos/NAME` and apply
   `ansible-eduwisp`. Test with `systemctl start eduwisp-backup.service eduwisp-backup-verify.service`
   («ripristino riuscito» for every database). Keep the passphrase and `borg key export --paper` off
   the server.
2. **Mail:** `eduwisp_smtp_host/port/user/password`, `eduwisp_alert_email`. Needed for alerts,
   parent sign-up and the lockout after wrong passwords.
3. **Proxy:** `eduwisp_proxy_only` and `eduwisp_proxy_addresses` on the servers; `eduwisp_rp_sites`
   on the proxy (names: lowercase letters, digits, `_`). CrowdSec
   ([ADR-0037](/docs/decisioni/0037-crowdsec-blocco-al-bordo-multi-lapi/)):
   `eduwisp_crowdsec_lapi_edge` and `eduwisp_crowdsec_register_bouncers` on the servers,
   `eduwisp_rp_crowdsec_lapis` on the proxy. Apply the servers first, then the proxy.
4. **Certificates:** nginx reads `/etc/ssl/eduwisp/sito.pem` and `sito.key`. Either Let's Encrypt in
   the installer, or a central ACME host copying them over SSH: `eduwisp_acme_deploy_key` (its public
   key) and `eduwisp_acme_deploy_from` (its address). Re-authorize after a reinstall.
5. **Final checks:** sites answer with a valid certificate over IPv4 and IPv6; `systemctl --failed`
   empty; CrowdSec bouncers validated; backup and restore test OK; VMs start at boot; ISO detached;
   credentials copied off each server.
