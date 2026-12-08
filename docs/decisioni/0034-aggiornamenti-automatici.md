---
title: "ADR-0034: Aggiornamenti automatici firmati delle app fuori da Google Play"
parent: Decisioni (ADR)
nav_order: 34
---

# ADR-0034: Aggiornamenti automatici firmati delle app fuori da Google Play

- **Stato:** Accettata (Michele Salerno, 2026-12-05)
- **Data:** 2026-12-05

## Contesto

Alcune app di EduWISP non passano da Google Play e si installano a parte: il **Controllo familiare per il telefono del figlio** ([eduwisp-family-android](https://github.com/EduWISP/eduwisp-family-android)), il **DPC** e l'**app Studente** sul tablet della scuola ([ADR-0023](0023-app-studente.md)), e il **Controllo familiare per Windows** ([eduwisp-family-windows](https://github.com/EduWISP/eduwisp-family-windows)). Queste app proteggono dei minori: devono restare aggiornate contro i difetti di sicurezza senza dipendere da chi le ha installate, che potrebbe non aggiornarle mai.

Un aggiornatore che scarica ed esegue codice sui dispositivi dei figli è però esso stesso un bersaglio: se qualcuno manomettesse una release, spingerebbe codice con permessi elevati (device-owner, amministratore, SYSTEM) su tutti i dispositivi. Il meccanismo va quindi legato a una firma nostra e messo sotto il controllo del genitore.

Google Play aggiorna già le app pubblicate lì (Famiglia, Scuola) e **vieta a un'app di scaricare e installare APK da fuori**: quelle restano su Play.

## Decisione

1. **Solo le app fuori da Play** si aggiornano da GitHub: Controllo familiare (Android e Windows), DPC e app Studente. Famiglia e Scuola restano aggiornate da Google Play.
2. **Firma obbligatoria.** Un aggiornamento si installa solo se la firma corrisponde a una chiave di EduWISP. Niente firma valida, niente aggiornamento, e avviso al genitore.
   - **Windows:** la release contiene il file `.ed25519`, una firma Ed25519 del programma con la chiave `vault_update_ed25519_key`; l'app porta dentro di sé la chiave pubblica e verifica con essa (nessuna dipendenza esterna).
   - **Android:** l'APK scaricato deve essere firmato con la stessa chiave dell'app già installata (lo impone anche Android) e l'app controlla l'impronta del certificato prima di proporre l'installazione.
3. **Il genitore autorizza.** Il dispositivo controlla GitHub a intervalli, scarica l'aggiornamento e ne verifica la firma; poi avvisa il genitore nell'app EduWISP Genitore: «Aggiornamento *X* pronto per *dispositivo*, lo autorizzi?». Si installa solo dopo l'ok del genitore.
4. **Installazione:** silenziosa dove la piattaforma lo consente (Windows, come servizio di sistema; tablet della scuola, dove il DPC è device-owner); sul telefono o PC personale del figlio con un ultimo tocco di conferma, perché Android (e Windows senza il nostro servizio) non permette a un'app di installarne un'altra in silenzio.
5. **Aggiornamenti di sicurezza:** una release può essere marcata «di sicurezza»; se il genitore ha attivato l'opzione «installa da solo gli aggiornamenti di sicurezza», questi si installano senza aspettare, sempre solo se firmati. Per gli altri aggiornamenti serve comunque l'autorizzazione.
6. **Mai declassare.** Si installa solo una versione più recente di quella presente.
7. **Registro.** Ogni controllo, download, verifica, autorizzazione e installazione resta nel registro del dispositivo e viene mostrato al genitore (versione e data). Un aggiornamento con firma non valida è un evento di sicurezza: avviso al genitore.
8. **App Studente (tablet della scuola):** non ha Internet ([ADR-0023](0023-app-studente.md)); la aggiorna il DPC, che a sua volta si aggiorna da GitHub o dal server della scuola. Il canale resta protetto dalla firma.

## Alternative considerate

- **Aggiornamento silenzioso senza autorizzazione:** più comodo, ma toglie al genitore il controllo su cosa gira sul dispositivo del figlio e non è comunque possibile in silenzio su un telefono personale.
- **Nessun aggiornamento automatico (solo manuale):** i dispositivi resterebbero indietro sulle correzioni di sicurezza, che è il rischio maggiore per dei minori.
- **Aggiornare anche le app di Play da GitHub:** violerebbe le regole di Google Play e creerebbe due canali in conflitto.

## Conseguenze

- Le correzioni di sicurezza arrivano in fretta su tutti i dispositivi, sotto il controllo del genitore.
- La chiave di firma degli aggiornamenti diventa critica: va tenuta nel vault e in copia fuori dal computer, come le altre chiavi di rilascio.
- Serve una pagina dei download pubblica con le release e le firme (vedi [`eduwisp.github.io`]).
- Va aggiornata la DPIA (misure tecniche) e descritto il comportamento nelle informative delle app.

## Norme di riferimento (da verificare con un legale e un DPO)

- Cyber Resilience Act (Reg. UE 2024/2847): obbligo di fornire aggiornamenti di sicurezza autenticati per tutta la vita del prodotto.
- GDPR artt. 25 e 32: sicurezza e protezione fin dalla progettazione.
- Trasparenza verso il minore e chi esercita la responsabilità genitoriale su cosa viene installato.
