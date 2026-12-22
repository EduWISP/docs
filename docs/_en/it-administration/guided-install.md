---
title: Guided install
parent: IT administration
nav_order: 3
---

# Guided install

Boot the EduWISP ISO. Without an [answers stick](unattended-install.md) the installer asks its
questions page by page (keyboard only works too: Tab, Enter): components, disk, network, server
names and domains, exposure (public IP or behind the proxy) and certificate, admin network and SSH
port, how the encrypted data opens at boot (TPM, Tang or by hand), administrator and passwords
(at least 12 characters, different), summary.

**Data code:** at the end the installer shows the data code. Write it down and keep it off the
server: it opens the data when automatic unlocking fails. Then remove the ISO and reboot; the first
boot installs everything in about 10 minutes.

**First login,** within 24 hours from the admin network: `ssh -p PORT root@IP`, check the host key
fingerprint against the console, log in with the root password chosen in the installer (no forced
change), paste your SSH public key and test it from a second window. From then on SSH accepts only
the key. After 24 hours: `eduwisp-start-config riapri` from the console.

**Credentials:** `/root/EDUWISP-CREDENZIALI-<type>.txt`, inside the encrypted volume. Copy it off the
server, then `shred -u` it.

**Management panel:** `https://IP:9443`, admin network only, user `admin` with the root password.

**Certificate:** self-signed at first (apps do not connect): put a valid one in `/etc/ssl/eduwisp/`
(`sito.pem`, `sito.key`) or pick Let's Encrypt in the installer.
