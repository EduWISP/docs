---
title: Collegare i server
parent: Amministrazione IT
nav_order: 5
---

# Collegare i server dopo l'installazione

Dopo l'installazione ogni server funziona da solo. Per collegarli tra loro (backup, posta, proxy,
certificati) si usano i ruoli Ansible di EduWISP dal PC dell'amministratore:

- [ansible-eduwisp](https://github.com/EduWISP/ansible-eduwisp), per Scuola e Famiglia;
- [ansible-eduwisp-backup](https://github.com/EduWISP/ansible-eduwisp-backup);
- [ansible-eduwisp-proxy](https://github.com/EduWISP/ansible-eduwisp-proxy).

Gli esempi usano dati finti (`example.org`, `192.168.1.x`). **Le password e le chiavi private
vanno in un vault Ansible** (`ansible-vault`), mai in chiaro e mai in un repository pubblico.

## L'inventario

Un esempio con i quattro server della pagina [Amministrazione IT](index.md):

```yaml
all:
  vars:
    ansible_user: root
    ansible_port: 2400
  hosts:
    scuola.example.org: {ansible_host: 192.168.1.27}
    famiglia.example.org: {ansible_host: 192.168.1.28}
    backup.example.org: {ansible_host: 192.168.1.29}
    proxy.example.org: {ansible_host: 192.168.1.30}
```

Il primo accesso SSH con la chiave deve essere già fatto, con la
[procedura guidata](installazione-guidata.md#il-primo-accesso) o con la
[chiavetta delle risposte](installazione-automatica.md).

## 1. Backup

I server Scuola e Famiglia scrivono i loro archivi cifrati sul server di backup. Il server di backup
non conosce le passphrase e può solo aggiungere archivi, mai cancellarli.

1. Su ogni server Scuola o Famiglia crea la chiave del backup:
   ```
   ssh-keygen -t ed25519 -N "" -f /root/.ssh/eduwisp_backup
   cat /root/.ssh/eduwisp_backup.pub
   ```
2. Metti le chiavi pubbliche nell'inventario del server di backup e applica il suo ruolo:
   ```yaml
   eduwisp_bk_clients:
     - name: scuola.example.org
       address: 192.168.1.27
       quota: 50G
       max_age_hours: 26
       key: "ssh-ed25519 AAAA… eduwisp-backup@scuola.example.org"
   ```
3. Sui server Scuola e Famiglia indica l'archivio remoto e applica `ansible-eduwisp`. Il ruolo crea
   l'archivio e i timer:
   ```yaml
   eduwisp_backup_repo: "ssh://borg@192.168.1.29:2400/srv/borg/repos/scuola.example.org"
   ```
4. Prova subito un backup e un ripristino:
   ```
   systemctl start eduwisp-backup.service eduwisp-backup-verify.service
   journalctl -u eduwisp-backup-verify -n 5
   ```
   Deve comparire «ripristino riuscito» per ogni database.
5. Conserva fuori dal server la passphrase (`/etc/<istanza>/borg_passphrase`) e la chiave
   dell'archivio (`borg key export --paper`). Senza, i backup non si aprono.

## 2. Posta

Serve per gli avvisi, la registrazione dei genitori e il blocco dopo le password sbagliate:

```yaml
eduwisp_smtp_host: mail.example.org
eduwisp_smtp_port: 587
eduwisp_smtp_user: avvisi@example.org
eduwisp_smtp_password: "{{ vault_smtp_password }}"
eduwisp_alert_email: it@example.org
```

## 3. Proxy

Il proxy è l'unico server con l'indirizzo pubblico: riceve HTTPS e lo inoltra agli altri.

- Sui server Scuola e Famiglia accetta solo il proxy:
  ```yaml
  eduwisp_proxy_only: true
  eduwisp_proxy_addresses: [192.168.1.30]
  ```
- Sul proxy elenca i siti. Il nome contiene solo lettere minuscole, numeri e `_`:
  ```yaml
  eduwisp_rp_sites:
    - {name: scuola, address: 192.168.1.27, port: 8443, domains: [scuola.example.org]}
    - {name: famiglia, address: 192.168.1.28, port: 8443, domains: [famiglia.example.org]}
  ```
- **CrowdSec** ([ADR-0037](../decisioni/0037-crowdsec-blocco-al-bordo-multi-lapi.md)): ogni server Scuola o Famiglia
  apre la sua LAPI al solo proxy e registra un bouncer con una chiave del vault. Il proxy si collega
  a tutte:
  ```yaml
  # Sul server Scuola
  eduwisp_crowdsec_lapi_edge: true
  eduwisp_crowdsec_register_bouncers:
    - {name: proxy-bordo, key: "{{ vault_crowdsec_edge_key_scuola }}"}
  # Sul proxy
  eduwisp_rp_crowdsec_lapis:
    - {name: scuola, url: "http://192.168.1.27:8080", bouncer_key: "{{ vault_crowdsec_edge_key_scuola }}"}
  ```

Applica prima i server Scuola e Famiglia, poi il proxy.

## 4. Certificati

nginx usa `/etc/ssl/eduwisp/sito.pem` (catena completa) e `/etc/ssl/eduwisp/sito.key`. Ci sono due
modi per avere un certificato valido:

- **Let's Encrypt sul server stesso**, da scegliere nell'installatore;
- **da una macchina centrale** che ottiene il certificato (per esempio con acme.sh e DNS-01) e lo
  copia sui server con SSH. Il ruolo autorizza la sua chiave pubblica, limitata al suo indirizzo:
  ```yaml
  eduwisp_acme_deploy_key: "ssh-ed25519 AAAA… acme-deploy@ca.example.org"
  eduwisp_acme_deploy_from: 192.168.1.14
  ```
  Dopo una reinstallazione la chiave va autorizzata di nuovo, poi si rilancia la copia.

## 5. Controlli finali

- I siti rispondono con il certificato valido, in IPv4 e in IPv6:
  `curl -sI https://scuola.example.org/`.
- Nessun servizio fallito su ogni server: `systemctl --failed`.
- Sul proxy i bouncer di CrowdSec sono attivi; sui server, `cscli bouncers list` mostra il proxy
  come «validated».
- Backup e prova di ripristino riusciti su ogni server Scuola e Famiglia.
- Le macchine ripartono da sole dopo un riavvio dell'hypervisor (su Proxmox: *Start at boot*).
- La ISO non è più collegata alle VM.
- Le credenziali di ogni server sono copiate fuori dal server.
