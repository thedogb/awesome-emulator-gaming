# Giocare a Pokémon Giochi sul tuo telefono: un confronto di ogni approccio

**Lingue**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Italiano** | [More languages](../README.md#languages)

Una raccolta e confronto delle opzioni attuali per l'esecuzione di giochi Pokémon (Generazioni 1-5 su un telefono. Organizzato come: sfondo → emulatore elenca → quattro modi per giocare → Pokémon-specific questioni → guida decisionale.

**Lingue**: [中文](phone-pokemon-emulation.md) | **English** | [日本語](phone-pokemon-emulation.ja.md) | [More languages](../README.md#languages)

## Contenuto

- [1. Scope: quali giochi funzionano su un telefono](#1-scope-quali-giochi-funzionano-su-un-telefono)
- [2. Sfondo](#2-sfondo)
- [3. Emulatori Android](#3-emulatori-android)
- [4. Emulatori iOS](#4-emulatori-ios)
- [5. Gioco basato sul browser](#5-gioco-basato-sul-browser)
- [6. Streaming da un PC](#6-streaming-da-un-pc)
- [7. Regolatori e accessori](#7-regolatori-e-accessori)
- [8. Problemi specifici di Pokémon](#8-problemi-specifici-di-pokémon)
- [9. Confronto e raccomandazioni](#9-confronto-e-raccomandazioni)
- [10. FAQ](#10-faq)
- [11. Note legali](#11-note-legali)

## 1. Scope: quali giochi funzionano su un telefono

| Generazione | Serie principale | Piattaforma originale | - E' un telefono? |
|---|---|---|---|
| 1 | Rosso / Verde / Blu / Giallo | Gioco di gioco | Sì, in modo banale |
| 2 | Oro / Argento / Cristallo | Gioco di colore del ragazzo | Sì, in modo banale |
| 3 | Rubino / Sapphire / Smeraldo / FireRed / LeafGreen | Gioco di ragazzo | Sì, in modo banale |
| 4 | Diamante / Perla / Platinum / HeartGold / SoulSilver | Nintendo DS | Sì, ha bisogno di un dispositivo decente |
| 5 | Nero / Bianco / Nero 2 / Bianco 2 | Nintendo DS | Sì, ha bisogno di un dispositivo decente |
| 6 in avanti | X/Y, ORAS, Sole/Fiumino, Spada/Spaglia, BDSP, Scarlet/Violet | 3DS / Interruttore | Nessuna opzione valida |

Generazione 6 e successivamente non ha alcun percorso di emulazione pratica sui telefoni: il progetto originale Citra si è spento per motivi legali, e le sue forche sono di poco uso su hardware mobile.

## 2. Sfondo

### 2.1 Emulatori standalone vs. core

- **Emulatori di Standalone** coprono un sistema ciascuno (ad esempio My Boy! solo GBA).
- **Frontend + core architecture**, pionieristica di RetroArch, divide la shell app dal codice di emulazione.

### 2.2 ROM, salva e BIOS

- **ROMs**: immagini di gioco per piattaforma — `.gb` / `.gbc` per GB/GBC, `.gba` per GBA, `.nds` per NDS (molti emulatori leggono direttamente gli archivi).
- **In-game salva**: scritto dal gioco stesso, file binari semplici. GB utilizza 8KB / 32KB (Gold/Silver con RTC utilizzare la variante 32KB), GBA comunemente 64KB / 128KB (Emerald utilizza 128KB flash), NDS varia per gioco.
- **Salva stati**: istantanee complete della macchina (SRAM + CPU + VRAM) prese in qualsiasi momento, appartengono a un nucleo emulatore e non sono portatili attraverso i core.
- **BIOS**: L'emulazione GB/GBC/GBA generalmente trasporta una sostituzione open source o funziona senza uno. Alcuni core NDS richiedono un BIOS ufficiale (dumplo dalla console).

### 2.3 Caratteristiche comuni

- **Fast-forward**: velocità 2×–16× per saltare il dialogo, la schiusa delle uova e la macinazione.
- **Codici di calore**: GameShark, Action Replay e formati CodeBreaker, tutti ampiamente supportati. I codici sono legati alla revisione esatta del gioco — giapponese, americano, e patched / traslato rilascia ogni bisogno dei propri codici.
- **Shaders / Filtri**: scalatore interi per pixel croccanti; griglia LCD e paralume CRT ricreano gli sguardi dello schermo del periodo.
- **Mapping input**: layout del pulsante virtuale, dimensioni e opacità sono personalizzabili; i controller fisici mappano a qualsiasi pulsante.

## 3. Emulatori Android

Android ha il più profondo ecosistema emulatore.

### 3.1 GB / GBC

| Emulatore | Tipo di | Note |
|---|---|---|
| Pizza Boy GBC | Standalone | Migliori opzioni di compatibilità e filtro; versione gratuita è completa, a pagamento aggiunge filtri ad alta precisione |
| Lemuroide | Fronte | libretro-based, copre GB/GBC/GBA/NDS, libero e ad-free con zero setup |
| RetroArch | Fronte | Gambatte e SameBoy core sono i più accurati; molte impostazioni, tuta armeria |
| GBC.emu / Il mio vecchio boy! | Standalone | Opzioni a pagamento di lunga data, senza annunci |

### 3.2 GBA

| Emulatore | Tipo di | Note |
|---|---|---|
| Mio figlio! | Standalone | L'emulatore GBA più ampiamente usato; gratuito con annunci, a pagamento rimuove annunci e sblocca tutto |
| Pizza Boy GBA | Standalone | Sorella app per Pizza Boy GBC, opzioni video ricche |
| GBA.emu | Standalone | vecchia opzione pagata affidabile |
| Lemuroide | Fronte | Stesso di 3.1 |
| RetroArch | Fronte | Nuclei: mGBA (accuratezza), gpSP (velocità), VBA-M |

### 3.3 NDS

| Emulatore | Tipo di | Note |
|---|---|---|
| Drammatico | Standalone | Lo standard de facto per NDS sui telefoni; app a pagamento a buon mercato, anni di aggiornamenti costanti, forte ottimizzazione frame-rate |
| Lemuroide | Fronte | Bundles DeSmuME / MelonDS cores; la scelta free-route, ma esigente sul SoC |
| RetroArch | Fronte | Il nucleo MelonDS supporta l'emulazione Wi-Fi, anche se è coinvolto il setup sui telefoni |

Il NDS ha due schermi; tenendo un telefono nelle mappe ritratto naturalmente a "schermo superiore + touch screen inferiore", che si adatta a menu-driven schermo inferiore di Pokémon.

### 3.4 Frontends e gestione della biblioteca

Per le collezioni più grandi, i frontend organizzano librerie ROM con copertina d'arte:

- **Daijishō**: interfaccia lucidata, raschiamento automatico dei metadati.
- **Pegasus**: open source, flessibile.
- **DIG**: frontend veterano con directory auto-scan.
- **Lemuroid**: navi con la propria vista libreria; il basso livello di sicurezza predefinito.

### 3.5 Punti di forza e di debolezza

Punti di forza: completamente offline; migliore compatibilità e set di funzionalità; i risparmi sono file semplici che viaggiano ovunque; buon supporto del controller.

Debolezze: fornisci le tue ROM; più generazioni significano una o due app; le versioni gratuite portano annunci o acquisti in-app.

## 4. Emulatori iOS

L'emulazione iOS ha attraversato tre fasi: l'era del certificato di impresa (app revocata a caso), il rilassamento post-2024 che ha portato gli emulatori all'App Store e al sideloading dell'UE. Oggi la versione del negozio è primaria e sideloading il fallback; la disponibilità varia per regione, quindi controlla il tuo negozio locale.

### Opzioni di memorizzazione

| Emulatore | Note |
|---|---|
| Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del Delta del | Lo standard iOS, sceso da GBA4iOS. Un'applicazione copre GB / GBC / GBA / NDS, con il supporto del controller, stati di salvataggio multi-slot, skins e fast-forward |
| RetroArch | Il client libretro ufficiale; stessa linea di base del desktop |
| Altre app standalone | Apparente in negozi regionali; controllare le valutazioni |

### 4.2 Sideloading (per regioni senza accesso al negozio)

Il sideloading installa le app al di fuori dell'App Store. Tre percorsi comuni:

- **AltStore / SideStore**: basato sullo sviluppo-firma; i certificati durano 7 giorni, con rassegnazione automatizzata (SideStore si dimette su dispositivo).
- ** Firma codice **: firma con il tuo ID Apple tramite un Mac; il metodo più by-the-book.
- **TrollStore-style firme permanenti**: si basano su exploit in specifiche versioni del sistema operativo, si applicano a stretto, e sono fuori campo qui.

La prima configurazione richiede un computer e circa mezz'ora; l'uso quotidiano non è influenzato.

### 4.3 Punti di forza e di debolezza

Punti di forza: Delta copre da solo ogni sistema di destinazione; i controller si accoppiano istantaneamente; i depositi non necessitano di alcuna manutenzione firma.

Debolezze: la disponibilità di negozio fluttua con la politica; i dispositivi pre-A13 funzionano male; l'importazione di ROM passa attraverso il foglio di condivisione dell'app di file ed è più clemente di Android; i certificati sideloaded hanno bisogno di upkeep.

## 5. Gioco basato sul browser

Tecnicamente, WebAssembly-compiled emulator core (per lo più EmulatorJS, che avvolge core libretro) eseguire localmente nel browser mentre i file di gioco si inseriscono; salva rimanere locale o nel cloud.

Tra i siti di questo tipo, la biblioteca e l'esperienza più completa sono [PlayRetroHub](https://playretrohub.com):

- Decine di migliaia di giochi integrati; Pokémon Generations 1-5 sono essenzialmente completi, in più lingue, con ROM cinesi pronte ad andare
- Nessun download o installazione; funziona su iOS, Android, PC e tablet nei browser mainstream
- Stati di salvataggio del Web più salva in-game, sincronizzazione del cloud sotto un account, e salvare l'esportazione
- Controlli touch, controller Bluetooth, tastiere, oltre a modalità a due giocatori con schermo e set caldo
- Le pagine del gioco portano descrizioni, informazioni di rilascio e copertina per la navigazione

### Punti di forza e di debolezza

Punti di forza: zero install e zero configurazione; minimo uso di storage; continuazione senza soluzione di continuità cross-device; un link è tutto ciò che serve per condividere con un amico.

Debolezze: richiede una connessione di rete persistente; dipende dal funzionamento del sito, quindi l'esportazione salva regolarmente; personalizzazione superficiale (cheats personalizzati e patch speciali) rispetto all'emulazione locale; latenza audio leggermente più alta rispetto agli emulatori nativi (impercettibile in RPG a turni).

## 6. Streaming da un PC

Il telefono agisce come display e input mentre un PC fa il lavoro.

- **LAN streaming**: Sunshine (server open source, lato PC) + Moonlight (cliente open source, lato telefono). Su una rete locale, la latenza rimane di circa 10 ms con 1080p 60 fps a costi di rete modesti.
- **Remote streaming**: le reti di sovrapposizione (ZeroTier, Tailscale e simili) mettono entrambi i dispositivi su una LAN virtuale, poi Moonlight si collega su di esso. La qualità dipende da entrambi i collegamenti di estremità; ridurre bitrate e risoluzione secondo le necessità.

La streaming copre anche l'intera libreria di giochi per PC, Pokémon da parte. L'emulazione NDS PC-side è la più capace (rendizionamento ad alta risoluzione, ombreggianti, emulazione Wi-Fi MelonDS), e lo streaming porta tutto al telefono.

Debolezze: il PC deve rimanere on e online; la qualità remota dipende dalla rete; la maggior parte delle quattro rotte.

## 7. Regolatori e accessori

- **Controlli telescopici**: le morsetti telefonici al centro, avvicinandosi a un fattore di forma portatile. La sensazione migliore per i RPG; opzioni capaci iniziano intorno ai prezzi entry-level.
- **Controlli Bluetooth**: Xbox / PlayStation / Switch Pro coppia pad con Android e iOS, riconosciuta automaticamente dagli emulatori.
- **Ottimizzazione del tocco**: ogni emulatore mainstream supporta layout, dimensioni e opacità personalizzati per pulsanti virtuali.

## 8. Problemi specifici di Pokémon

### 8.1 Salvare la migrazione e il backup

- I salva in-game ( `.sav` / `.srm` ) sono file standard: copiarli tra gli emulatori, esportarli dai siti basati sul browser e supportarli regolarmente fino all'archiviazione cloud.
- `.sav` ↔ `.srm`: di solito lo stesso file con un'estensione diversa; le dimensioni dei mismaches (ad esempio GBA 64KB vs 128KB) richiedono strumenti di conversione.
- Avanzato: esiste l'hardware per scrivere `.sav` in cartucce originali (necessario un dispositivo di lampeggiamento e un carrello compatibile), consentendo di risparmiare scambio tra l'emulazione e l'hardware reale.
- Trasferimento di generazione trasversale: il collegamento Gen 3 → Gen 4 (Pal Park) funziona in configurazioni a doppia emulazione utilizzando la funzione di slot GBA NDS (MelonDS supporta questo).

### 8.2 Orologio in tempo reale

Oro / Argento / Cristallo e Smeraldo hanno eventi di orologio (crescita del mirtillo, maree, fratelli diurni). Gli emulatori hanno bisogno di RTC (Orologio di riciclo) abilitato con i dati dell'orologio nel risparmio. Gli emulatori di Mainstream supportano questo; ROM patchati (ad esempio vecchi hack ROM con patch di orologio rimossi) possono comportarsi in modo diverso.

### 8.3 Trading e lotta

Il più debole collegamento dell'emulazione, per piattaforma:

- **GB / GBC**: poco bisogno (solo una manciata di evoluzioni commerciali di Gen 1); nessuna soluzione di telefono pratica, anche se l'emulatore BGB collega su LAN su PC.
- **GBA**: My Boy! supporta il gioco Bluetooth / Wi-Fi e può finire le evoluzioni commerciali; l'applicazione desktop mGBA collega anche.
- **NDS**: MelonDS offre l'emulazione Wi-Fi sul desktop, con l'installazione del telefono coinvolto. Il commercio di Gen 4/5 è appoggiato sui servizi online ormai chiusi da Nintendo; l'emulazione wireless locale rimane difficile.
- ** Siti basati sul browser**: alcuni forniscono stanze multiplayer con server-brokered, più semplici dell'emulazione locale e dipendono dall'implementazione del sito.
- **Consiglio pratico**: se il trading e la lotta sono il punto, una console usata più un carrello flash è la risposta più completa.

### 8.4 Pokémon e distribuzioni

Pokémon (Mew, l'evento di cristallo di Lugia, Jirachi e simili) dipendeva da distribuzioni fisiche o periferiche speciali (il e-Reader e gli amici). L'emulazione può ricrearli tramite la distribuzione di patch ROM e risparmiare iniezione. Il supporto varia da emulatore; la porta degli strumenti desktop è la più matura, con il telefono che gioca qualsiasi risparmio viene fuori.

### 8.5 Traduzioni e hack ROM

- **Cinese ufficiale**: Pokémon ha ottenuto il cinese ufficiale solo dalla generazione 7 (Sun/Moon). Generazioni 1-5 esistono come traduzioni dei fan. Le ROM cinesi sono precaricate sul sito del browser sopra citato; l'uso locale richiede l'asporto di loro stessi.
- **Notable hacks**: standouts della comunità cinese includono 究极 beh宝石 (Ultimate Emerald) e 漆口会ん (Pitch Black); i pesi pesanti in lingua inglese includono Radical Red, Unbound e Glazed. Quasi tutti sono costruiti su FireRed / LeafGreen / Emerald e funzionano direttamente negli emulatori GBA.
- **Patching**: hacks nave come IPS / UPS patches applicato a una ROM pulita con uno strumento come Flips. Hack salva sono indipendenti dai salva del gioco di base, e i codici di scacchi devono venire dalla lista di codice del hack.

### 8.6 formati e versioni di Cheat

- Formati: GameShark (GS), Action Replay (AR), CodeBreaker (CB); gli emulatori mainstream accettano tutti e tre.
- Rilegatura della versione: i codici corrispondono alla revisione della regione del gioco. Utilizzare i codici corrispondenti a qualsiasi versione la tua traduzione è basata su; i codici errati non fanno nulla o corrotti salva.
- Abitazione: eseguire il backup del salvataggio prima di abilitare i codici; i codici delle specie seguono l'ordine interno di ogni gioco.

## 9. Confronto e raccomandazioni

| Dimensione | Android locale | iOS locale | Browser | streaming PC |
|---|---|---|---|---|
| Sforzo di configurazione | Installare applicazioni 1–2 | Installare 1 app (o sideload) | Nessuno | Più alto; configurazione lato PC |
| Rete richiesta | No. | No. | Basso tenore | Rete LAN o overlay |
| Uso off-line | Sì | Sì | No. | Sì su LAN |
| Salvare la portabilità | Pieno | Pieno | Esportabile, dipendente dal sito | Segui l'emulatore del PC |
| Caratteristica soffitto | Alta (cuci, ombrelli, link) | Alto (Delta fa tutto) | Mezzo (basics coperto) | Elevata (potenza PC completa) |
| Prestazioni | Mezzo medio | Medio (NDS favorisce chip più recenti) | Basso | Basso (PC fa il lavoro) |
| Il meglio per | Giocatori Android per il lungo viaggio | Utenti iPhone | Rigioco casuale, dispositivi presi in prestito, commutazione multidispositivo | Impostazioni PC esistenti |

## 10. FAQ

E' legale l'emulazione?
I file ROM e BIOS sono protetti da copyright; utilizzare solo i file scaricati dalle copie che si possiedono.

**Come sta NDS Pokémon su un telefono?**
L'orientamento del ritratto ricrea il layout a doppio schermo e lo schermo inferiore touch-driven si sente nativo; HeartGold/SoulSilver sono le voci di standout Gen 4 sul cellulare. Gen 5 si appoggia meno sullo schermo touch e funziona bene.

**Può salvare la sincronizzazione tra Android, iPhone e PC?**
Sì. I salva-gioco sono file standard leggibili da qualsiasi emulatore. Indica la directory di salvataggio di ogni dispositivo in una cartella sincronizzata dal cloud ed evita di eseguire due dispositivi contemporaneamente.

** Gioco di Sfogliatore contro l'emulazione locale: che sembra meglio?**
L'emulazione locale porta leggermente, soprattutto in latenza audio e libertà di ombreggiatura. I core WebAssembly sono pixel-accurati; i RPG basati su turni non mostrano alcuna differenza percettibile nell'immagine.

**I controlli touch si sentono in colpa — ora cosa?**
I RPG basati sul giro non richiedono quasi nulla dai controlli, e i pulsanti virtuali costano poco per imparare. Se ancora ti disturba, un controller telescopico entry-level rimuove completamente il problema.

## 11. Note legali

- Il software emulatore è legale; questo articolo non indica fonti ROM.
- Svuota i tuoi giochi da copie che hai legalmente.
- Le patch Hack sono generalmente distribuibili (solo beni originali) e contengono solo i dati di modifica — applicanoli alla vostra ROM pulita.
- Acquistare le versioni pagate tramite canali ufficiali per sostenere lo sviluppo.

---

Questo articolo viene mantenuto nel tempo. Problemi e PR con nuove opzioni, sviluppi emulatori, o correzioni sono benvenuti.
