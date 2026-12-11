---
title: Test di penetrazione
parent: Sicurezza e privacy
nav_order: 4
---

# Test di penetrazione

- **Data:** 2026-12-10
- **Tipo:** valutazione autorizzata, non distruttiva, su infrastruttura propria
- **Collegato a:** [ADR-0025](../decisioni/0025-sicurezza-dati-minori.md)

Questa pagina documenta gli strumenti usati e i risultati ottenuti. Per tutela dei
sistemi, qui sono omessi indirizzi IP, nomi host interni e ogni dettaglio utile a un
attacco; il rapporto completo resta un documento riservato, non pubblico.

## Ambito e metodo

Valutazione dei sistemi EduWISP esposti su internet, eseguita con autorizzazione del
titolare, con prove **non distruttive** da due punti di vista:

- dalla **rete di gestione** interna;
- da **internet reale**, instradando il traffico attraverso la rete mobile di un
  dispositivo in tethering, per confermare il percorso esterno.

Le prove attive sono state dirette all'ambiente di **demo** (soli dati di esempio),
per non toccare mai dati reali. Gli ambienti di backup sono stati verificati **non
esposti**; il sito pubblico (GitHub Pages) è escluso perché di terzi.

## Strumenti

Da una macchina virtuale **Kali Linux 2026.3**:

| Strumento | Uso |
|-----------|-----|
| `nmap` | porte e servizi esposti, interni ed esterni |
| `whatweb` | identificazione della tecnologia web |
| `wafw00f` | rilevamento di Web Application Firewall |
| `sslscan` | protocolli e cifrari TLS |
| `nikto` | problemi noti dei server web |
| `nuclei` | oltre 1287 modelli di vulnerabilità note |
| `curl` | verifiche mirate di intestazioni, metodi e percorsi |

Le prove sui permessi applicativi sono state eseguite via HTTPS con due famiglie di
prova, un account in sola lettura e token reali dell'app; i dati di prova sono stati
rimossi al termine.

## Risultati

**Esito: postura di sicurezza buona. Nessun rilievo grave o critico.** La scansione
`nuclei` non ha prodotto rilievi di livello basso o superiore (solo voci informative).

| # | Rilievo | Gravità | Stato |
|---|---------|---------|-------|
| 1 | Mancava l'intestazione Content-Security-Policy | Media | Corretto e riverificato |
| 2 | SSH raggiungibile dalla rete interna | Bassa | Filtrato da internet; accesso solo a chiave |
| 3 | HSTS senza `includeSubDomains` | Bassa | Corretto e applicato |
| 4 | Nessun Web Application Firewall | Bassa | **Attivato**: CrowdSec distribuito, blocco al bordo |
| 5 | Amministrazione raggiungibile da internet | Bassa / Info | Accettato dietro login + verifica in due passaggi; restrizione pronta |
| 6 | Intestazioni duplicate e una mancante | Cosmetico | Corretto e applicato |

Il rilievo medio (Content-Security-Policy) è stato **corretto e riverificato durante
la valutazione stessa**. I rilievi di livello basso e cosmetico sono stati corretti e
applicati ai server (HSTS, intestazioni) o predisposti nel playbook (WAF CrowdSec,
opzionale e attivabile per singolo server). L'accesso all'amministrazione da internet
è stato accettato dietro autenticazione, verifica in due passaggi obbligatoria e
limite tentativi, con la restrizione a reti note pronta all'uso.

## Cosa è risultato solido

- **Superficie esterna minima:** da internet rispondono solo i servizi web; database,
  cache e applicazione interna risultano filtrati.
- **TLS:** solo 1.2 e 1.3 (le versioni vecchie sono rifiutate), certificato valido.
- **Intestazioni di sicurezza** complete: HSTS, `X-Frame-Options: DENY`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`
  (camera, microfono e GPS disattivati) e ora Content-Security-Policy.
- **Cookie:** sessione `HttpOnly` + `Secure`; CSRF `Secure` + `SameSite=Lax`.
- **Metodi HTTP** limitati a quelli sicuri; percorsi sensibili tutti bloccati;
  nessun elenco di directory; path traversal respinto.
- **Limite anti-forza-bruta** attivo sull'accesso.
- **API:** ogni endpoint richiede un token valido; nessuna fuga di informazioni negli
  errori.

## Prove sui permessi

Eseguite sulla demo, tutte **superate**:

- **Isolamento tra genitori:** un genitore accede solo ai propri figli; ogni accesso
  o modifica ai dati di un'altra famiglia è respinto, in entrambe le direzioni.
- **Account in sola lettura:** legge solo il figlio di cui è familiare e non può
  modificare nulla.
- **Confine dispositivo / genitore:** le credenziali di un ruolo non valgono per
  l'altro; un dispositivo non può indirizzarne un altro.
- **Verifica in due passaggi** obbligatoria per il controllo familiare.
- **La scuola non vede il GPS** ([ADR-0024](../decisioni/0024-controllo-familiare-completo.md)):
  garantito dal filtro per familiare, dal fatto che nessun modello del controllo
  familiare è registrato nell'amministrazione, e dalla posizione cifrata a riposo
  ([ADR-0025](../decisioni/0025-sicurezza-dati-minori.md)). Un test automatico in CI
  blocca ora ogni regressione di questi controlli.

## Da completare

- Applicazione ai server dei rilievi #3 e #6 con il deploy (fatta e verificata).
- WAF CrowdSec (#4): **fatto**. Architettura distribuita (rilevamento sugli app server dai log HTTP con IP reali, blocco nftables sul proxy, o tutto in locale su un server indipendente); whitelist delle reti private e dei crawler legittimi. Attivo con blocco reale in produzione e incluso nella ISO EduWISP Family.
- Scansione autenticata di applicazione e API con OWASP ZAP (approfondimento
  facoltativo).
