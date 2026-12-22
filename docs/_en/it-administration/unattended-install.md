---
title: Unattended install
parent: IT administration
nav_order: 4
---

# Unattended install from the answers stick

With the **answers stick** the administrator answers the questions once, on their own PC, then
installs every machine (school, family, proxy, backup) without typing anything at the console.
See [ADR-0041](/docs/decisioni/0041-installazione-automatica/). Usually there is a single IT
administrator who always uses the same stick and the same passwords for every machine.

## How it works

1. On the administrator's PC, `eduwisp-risposte.py crea` asks the questions (passwords included)
   and builds **one ISO** for all machines, labelled `EDUWISPDATA`.
2. The ISO goes into the VM's second CD drive, or the answers are copied to a USB stick for
   physical machines.
3. The machine boots the EduWISP ISO. **The installer's first step is to look for the stick.** If it
   finds it, it picks the machine by its network card's MAC address, shows the summary for 30
   seconds (Esc cancels) and installs on its own.
4. No stick, or invalid answers: the usual guided installer opens, with the reason shown and the
   fields already filled in.

## 1. Prepare the answers

Only **Python 3** is needed, on **Linux, Windows or Mac**:

```
python3 risposte/eduwisp-risposte.py crea eduwisp.json eduwisp-risposte.iso      # Linux, Mac
py risposte\eduwisp-risposte.py crea eduwisp.json eduwisp-risposte.iso           # Windows
```

Passwords are not shown while typed and only their hashes are saved. Keep `eduwisp.json`: next
time the tool offers its values and Enter keeps them. The Italian page shows a full example session.

## 2. Bring the answers to the machine

- **VM:** upload `eduwisp-risposte.iso` and attach it as the VM's second CD drive.
- **Physical machine:** plug any FAT or exFAT USB stick into your PC and run
  `eduwisp-risposte.py chiavetta eduwisp.json E:\` (Mac `/Volumes/…`, Linux `/media/…`). The tool
  copies the answers and labels the stick `EDUWISPDATA`. Such a stick stays writable and receives
  the encrypted credentials of every machine; an ISO is read-only.

## 3. The install

![Unattended install summary with the countdown]({{ '/assets/images/installazione-automatica/1-riepilogo-automatico.png' | relative_url }})

![Unattended install finished]({{ '/assets/images/installazione-automatica/3-installazione-completata.png' | relative_url }})

If the machine boots the ISO again right after an unattended install with the same answers, the
installer does **not** wipe it again: remove the ISO and reboot.

![Already installed: the installer does not redo it]({{ '/assets/images/installazione-automatica/4-gia-installata.png' | relative_url }})

## 4. After the install

- Log in with your SSH key straight away: `ssh -p 2400 root@IP`.
- The passwords are the ones you chose, the same on every machine.
- The credentials file is named after the install type, for example
  `EDUWISP-CREDENZIALI-backup.txt`. It holds the **data code** and the backup passphrase. It is in
  `/root/` inside the encrypted volume, in `/root/…age` encrypted for your SSH keys and, when the
  stick is writable, also on the stick (encrypted copy only). Read it with
  `age -d -i ~/.ssh/YOUR_KEY FILE.age`.

## Security

- No cleartext passwords in the answers: only hashes.
- The disk is wiped only when the answers confirm it, and is chosen automatically only when there
  is exactly one suitable disk. The answers stick is never offered as a target.
- Whoever holds the stick can install machines but cannot read the passwords; the credentials on
  the stick are encrypted for the administrator's SSH keys.
