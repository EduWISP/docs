---
title: Requirements and ISO
parent: IT administration
nav_order: 1
---

# Requirements and ISO

## What you need

Per server: a 64-bit PC or VM, 2 CPUs, 4 GB RAM, **one disk** of 40 GB (20 minimum; it is wiped),
Internet and a fixed IP address on the school network (the proxy also needs a public IP). BIOS or
UEFI, Secure Boot supported. Protect the data outside the server too: VM backups (for example
Proxmox Backup Server) or at least RAID 1 on hardware. With a **TPM 2.0** the encrypted data opens
by itself at boot; on Proxmox add *TPM State* v2.0 to the VM.

## Download and verify

From the [eduwisp-iso releases](https://github.com/EduWISP/eduwisp-iso/releases/latest) download
`eduwisp-amd64.iso`, `.sha256` and `.asc`. The release key `chiave-rilasci.asc` is in the
[eduwisp-iso](https://github.com/EduWISP/eduwisp-iso) repository.

```
sha256sum -c eduwisp-amd64.iso.sha256                  # Windows: certutil -hashfile eduwisp-amd64.iso SHA256
gpg --import chiave-rilasci.asc                        # Windows: Gpg4win
gpg --verify eduwisp-amd64.iso.asc eduwisp-amd64.iso
```

`gpg` must report a good signature from «EduWISP rilasci», key fingerprint
`4581 2A28 3534 41A7 D49E  637B E7FE 0850 F550 CB95`.

## Boot medium

- **VM:** upload the ISO to the hypervisor and attach it to the VM's CD drive.
- **Computer:** write it to a USB stick with balenaEtcher, Rufus or `dd`.
