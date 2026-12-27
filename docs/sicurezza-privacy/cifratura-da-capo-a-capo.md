---
title: Cifratura da capo a capo (bozza del progetto)
parent: Sicurezza e privacy
nav_order: 9
---

# Cifratura da capo a capo: bozza del progetto

> **Bozza, da rivedere.** È il progetto tecnico dell'[ADR-0032](/docs/decisioni/0032-cifratura-da-capo-a-capo/), scritto il 27 dicembre 2026. Non c'è ancora codice. Prima di usarlo con dati veri serve la **revisione crittografica esterna** che l'ADR richiede. Le domande per chi lo rivede sono in fondo.

## Obiettivo

Chi amministra o ospita il server famiglia non deve poter leggere né falsificare i dati del controllo familiare: posizione, uso e elenco delle app, luoghi, rubrica, richieste e regole. Il server conserva e inoltra blocchi cifrati che non sa aprire.

Restano fuori dall'obiettivo, e vanno dichiarati: i **metadati** (chi, quando, quanto grande), chi ha in mano un telefono sbloccato, e un'app modificata installata al posto di quella vera (lo coprono la firma degli aggiornamenti dell'ADR-0034 e le build riproducibili).

## Principi

- **Niente crittografia inventata.** Solo costruzioni standard con specifiche pubbliche e vettori di prova, usate da librerie libere mantenute.
- **Stessa libreria ovunque si può:** [Tink](https://github.com/tink-crypto) (Apache-2.0) esiste per Java/Kotlin, Go e Python. Su iPhone, quando ci sarà (ADR-0014), CryptoKit di Apple implementa le stesse costruzioni standard, quindi i formati restano compatibili. Questo rispetta anche la regola sui negozi di app: nessuna dipendenza che un negozio possa vietare.
- **Il server non fa crittografia nuova:** conserva blocchi opachi. Non serve una libreria crittografica nuova sul server.

## Costruzioni scelte

| Uso | Costruzione | Specifica |
|---|---|---|
| Cifrare per un destinatario | HPKE, modalità base, `DHKEM(X25519, HKDF-SHA256)`, `HKDF-SHA256`, `ChaCha20-Poly1305` | RFC 9180 |
| Cifrare il contenuto una volta sola | `ChaCha20-Poly1305` con chiave casuale da 256 bit | RFC 8439 |
| Firmare | Ed25519 | RFC 8032 |
| Impronte e catena del registro | SHA-256 | FIPS 180-4 |
| Codice di recupero → chiavi | HKDF-SHA256 da 128 bit casuali | RFC 5869 |

ChaCha20-Poly1305 al posto di AES-GCM perché è veloce anche sui telefoni economici senza istruzioni AES. Il nonce di HPKE è gestito dalla costruzione, quindi non c'è da inventarsi niente sui nonce.

## Chiavi

Ogni **dispositivo** ha due coppie di chiavi a lunga durata, generate sul dispositivo e mai inviate:

- una per **firmare** (Ed25519);
- una per **ricevere** dati cifrati (X25519).

Dispositivi coinvolti: il telefono e il computer del figlio, e il telefono di ogni familiare con l'app Genitore. Il portale web non ha chiavi e quindi non mostra questi dati (limite già scritto nell'ADR).

**Custodia sul dispositivo.** Android Keystore non gestisce X25519/Ed25519 su tutti i telefoni. Si fa come Tink già prevede: le chiavi stanno in un mazzo cifrato con una chiave AES-256-GCM che non esce dal Keystore (StrongBox dove c'è). Su Windows, Linux e Mac il mazzo è cifrato con il portachiavi del sistema (DPAPI, Secret Service, Keychain).

## Registro dei dispositivi

Il punto più delicato: come fa un telefono a sapere che una chiave pubblica appartiene davvero a un familiare, e non al server?

Ogni famiglia ha un **registro dei dispositivi**: una catena di voci, ciascuna con

- numero progressivo e impronta SHA-256 della voce precedente;
- l'operazione (aggiunto, tolto), il tipo (figlio, genitore, recupero), il nome mostrato, le due chiavi pubbliche;
- la **firma** di un dispositivo genitore già nel registro (o della chiave di recupero).

Il server conserva e distribuisce il registro, ma non può aggiungere voci, perché non ha chiavi di firma valide. Ogni dispositivo controlla tutta la catena, ricorda l'ultima voce vista e rifiuta un registro che torna indietro o che si biforca. Ogni voce nuova fa comparire una notifica su **tutti** i dispositivi, figlio compreso: è il punto 4 dell'ADR.

La prima voce la firma il primo telefono del genitore: è l'**ancora di fiducia** della famiglia. La sua impronta, in forma leggibile, si può confrontare a voce tra familiari.

## Collegamento con il QR

Oggi il QR contiene il codice di collegamento. Con la cifratura aggiunge:

- l'impronta dell'ultima voce del registro;
- un **segreto da 128 bit** che non passa mai dal server.

Il telefono del figlio genera le sue chiavi e manda al server la chiave pubblica con un HMAC-SHA256 calcolato con quel segreto. Il telefono del genitore controlla l'HMAC, poi firma la voce che aggiunge il figlio al registro. Il figlio controlla che il registro ricevuto abbia l'impronta del QR. Così un server compromesso non può sostituire né la chiave del figlio né quella del genitore.

**Codice scritto a mano** (senza fotocamera): 10 caratteri sono troppo pochi per fare da segreto. In questo caso entrambi gli schermi mostrano **sei cifre di verifica** e il genitore conferma che coincidono. Le cifre non possono venire solo dalle due chiavi: un server in mezzo proverebbe un milione di chiavi finché le cifre tornano. Si usa quindi un **impegno**, come nel confronto numerico del Bluetooth: il figlio manda prima l'impronta delle sue chiavi e di un numero casuale; solo dopo il genitore manda chiavi e numero suo; poi il figlio rivela i suoi. Le cifre si calcolano da chiavi e numeri casuali, e chi sta in mezzo ha una probabilità su un milione di farle coincidere.

## Dal figlio ai genitori

Per ogni dato (per esempio una posizione):

1. il dispositivo del figlio prepara il contenuto, con tipo, data e ora e numero del registro;
2. lo **firma** con la sua chiave Ed25519;
3. lo cifra **una volta** con una chiave casuale (ChaCha20-Poly1305);
4. cifra quella chiave con HPKE per **ogni dispositivo genitore** del registro;
5. manda al server il blocco: versione del formato, numero del registro, destinatari, chiavi cifrate, contenuto cifrato.

Nei dati associati della cifratura entrano figlio, tipo di dato e numero del registro, così il server non può spostare un blocco da un figlio all'altro o da un tipo all'altro senza che i telefoni se ne accorgano.

Un telefono genitore aggiunto dopo **non legge lo storico** cifrato prima: è voluto, ed è coerente con la conservazione breve (punto 7 dell'ADR). Un telefono tolto dal registro non riceve più niente da quel momento.

## Dai genitori al figlio

Le regole (orari, limiti, app, filtro web, rubrica) diventano un documento con:

- un **numero di versione** che cresce sempre;
- il numero del registro;
- la firma del telefono del genitore che le ha cambiate.

Il documento è cifrato con HPKE per i dispositivi del figlio. Il figlio rifiuta regole senza firma valida di un genitore del registro, o con versione minore o uguale a quella che ha. **I numeri di emergenza non dipendono dalle regole** e restano sempre chiamabili, anche con regole rifiutate.

## Telefono nuovo e recupero

- **Con un altro familiare collegato:** il telefono nuovo mostra un QR con le sue chiavi; il familiare lo inquadra e firma la voce del registro.
- **Con il codice di recupero:** alla creazione della famiglia l'app Genitore genera 128 bit casuali e li mostra una sola volta come **12 parole** da conservare su carta. Dalle parole si ricavano con HKDF due chiavi di recupero, la cui parte pubblica è nel registro. Con le parole si firma l'aggiunta del telefono nuovo; poi l'app propone un codice di recupero nuovo.
- **Persi tutti i telefoni e il codice:** lo storico non si legge più. Il dispositivo del figlio si ricollega con un registro nuovo. Per evitare che lo faccia chi ruba l'account del genitore, il figlio deve vedere la richiesta e servirà **un gesto sul dispositivo del figlio**, per esempio il PIN del genitore già impostato lì. Il dettaglio va ancora progettato, come l'ADR dice.

## Cosa cambia sul server

| Oggi | Con la cifratura |
|---|---|
| Decifra posizione, app, luoghi, rubrica, tentativi del filtro | Conserva blocchi opachi, con la data e il tipo in chiaro |
| Calcola totali del tempo d'uso e avvisi | Li calcola il dispositivo del figlio, che manda l'avviso già cifrato |
| Notifica al genitore con il contenuto | Notifica solo «c'è un avviso nuovo»; il testo lo apre l'app |
| Mostra i dati nel portale web | Il portale mostra solo dati non sensibili (account, dispositivi, stato) |
| Mappe dal proprio server | Da decidere: zone scaricate sul telefono, oppure tessere da un servizio esterno dichiarato |

I campi in chiaro che il server deve ancora vedere per funzionare (stato delle protezioni, ultima ora di contatto, funzioni supportate) restano tali e vanno elencati nella DPIA come metadati.

## Ordine dei lavori

1. **Prototipo** fuori dai moduli: le due coppie di chiavi, il registro, il collegamento con il QR e un blocco cifrato, in Kotlin e in Go con Tink. Gli stessi **vettori di prova** devono passare in entrambe le lingue. **Fatto:** [eduwisp-cifratura](https://github.com/EduWISP/eduwisp-cifratura), con il formato byte per byte.
2. **Revisione esterna** del prototipo e di questa pagina.
3. **Posizione** (punto 6 dell'ADR), dietro una versione del protocollo: una famiglia passa alla cifratura solo quando **tutti** i suoi dispositivi la supportano, come già si fa per le funzioni dichiarate. Niente famiglie a metà.
4. Poi uso delle app, elenco delle app, luoghi, rubrica, richieste e tentativi del filtro web.
5. Regole firmate dai genitori.

## Domande per la revisione

1. Il registro a catena con firme dei dispositivi genitore basta, o serve un registro pubblico verificabile (key transparency)?
2. Il collegamento con HMAC e segreto nel QR, e l'impegno con le sei cifre per il codice scritto: ci sono attacchi da parte del server durante i 15 minuti di validità?
3. Firmare e poi cifrare per più destinatari: i dati associati scelti bastano contro lo spostamento dei blocchi?
4. Mazzo di chiavi Tink con chiave nel Keystore: è adeguato sui telefoni senza StrongBox?
5. Codice di recupero da 128 bit in 12 parole: lunghezza e derivazione adeguate?
6. Ricollegamento dopo la perdita di tutto: il gesto sul dispositivo del figlio è sufficiente contro il furto dell'account del genitore?
