---
title: Requisiti e ISO
parent: Amministrazione IT
nav_order: 1
---

# Requisiti e ISO

## Cosa serve

Per ogni server:

- un PC o una VM a 64 bit, con 2 CPU e 4 GB di RAM;
- **un solo disco**, da 40 GB (minimo 20). L'installazione lo cancella;
- la connessione a Internet;
- un indirizzo IP fisso nella rete della scuola. Per il proxy serve anche un IP pubblico.

Funziona con BIOS e UEFI, anche con **Secure Boot** attivo.

**I dati vanno protetti anche fuori dal server.** In una VM servono i backup della VM, per esempio
con Proxmox Backup Server. Su un computer serve almeno un RAID 1.

Se il server ha un **TPM 2.0**, i dati cifrati si aprono da soli all'avvio. Su Proxmox va aggiunto
alla VM: *Hardware → Add → TPM State*, versione 2.0.

## Scaricare la ISO

Dalle [release di eduwisp-iso](https://github.com/EduWISP/eduwisp-iso/releases/latest) scarica:

- `eduwisp-amd64.iso`, la ISO;
- `eduwisp-amd64.iso.sha256`, l'impronta;
- `eduwisp-amd64.iso.asc`, la firma di EduWISP.

## Verificare la ISO

Prima di usarla, controlla che sia proprio quella pubblicata da EduWISP. Serve la chiave dei
rilasci, `chiave-rilasci.asc`, che si trova nel repository
[eduwisp-iso](https://github.com/EduWISP/eduwisp-iso).

Su Linux e Mac:

```
sha256sum -c eduwisp-amd64.iso.sha256
gpg --import chiave-rilasci.asc
gpg --verify eduwisp-amd64.iso.asc eduwisp-amd64.iso
```

Su Windows, con [Gpg4win](https://www.gpg4win.org/):

```
certutil -hashfile eduwisp-amd64.iso SHA256
gpg --import chiave-rilasci.asc
gpg --verify eduwisp-amd64.iso.asc eduwisp-amd64.iso
```

L'impronta stampata da `certutil` deve essere uguale a quella del file `.sha256`. `gpg` deve
rispondere «Firma valida» (*Good signature*) da «EduWISP rilasci». L'impronta della chiave è:

```
4581 2A28 3534 41A7 D49E  637B E7FE 0850 F550 CB95
```

## Preparare il supporto

- **VM:** carica la ISO nello storage delle ISO dell'hypervisor e collegala al lettore CD della VM.
- **Computer:** scrivi la ISO su una chiavetta USB con balenaEtcher (Linux, Windows, Mac), Rufus
  (Windows) o `dd` (Linux, Mac). La chiavetta verrà cancellata.

Poi passa all'[installazione guidata](installazione-guidata.md) o a quella
[automatica](installazione-automatica.md).
