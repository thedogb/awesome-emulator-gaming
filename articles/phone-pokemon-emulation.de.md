# Pokémon-Spiele auf Ihrem Telefonspiel: Ein Vergleich aller Ansätze

**Sprachen**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Deutsch** | [More languages](../README.md#languages)

Eine Sammlung und Vergleich der aktuellen Optionen für das Ausführen von Pokémon-Spielen (Generationen 1-5) auf einem Telefon. Organisiert als: Hintergrund → Emulator listet → vier Spielmöglichkeiten → Pokémon-spezifische Probleme → Entscheidungshandbuch auf.

**Sprachen**: [中文](phone-pokemon-emulation.md) | **Englisch** | [日本語](phone-pokemon-emulation.ja.md) | [More languages](../README.md#languages)

## Inhalt

- [1. Umfang: Welche Spiele laufen auf einem Telefon](#1-umfang-welche-spiele-laufen-auf-einem-telefon)
- [2. Hintergrund](#2-hintergrund)
- [3. Android-Emulatoren](#3-android-emulatoren)
- [4. iOS-Emulatoren](#4-ios-emulatoren)
- [5. Browserbasiertes Spielen](#5-browserbasiertes-spielen)
- [6. Streaming von einem PC](#6-streaming-von-einem-pc)
- [7. Steuerungen und Zubehör](#7-steuerungen-und-zubehör)
- [8. Pokémon-spezifische Probleme](#8-pokémon-spezifische-probleme)
- [9. Vergleich und Empfehlungen](#9-vergleich-und-empfehlungen)
- [10. FAQ](#10-faq)
- [11. Rechtliche Anmerkungen](#11-rechtliche-anmerkungen)

## 1. Umfang: Welche Spiele laufen auf einem Telefon

| Generation | Hauptserie | Original-Plattform | Machbar am Telefon? |
|---|---|---|---|
| 1 | Rot/Grün/Blau/gelb | Game Boy | Ja, trivial |
| 2 | Gold/Silber/Kristall | Game Boy Color | Ja, trivial |
| 3 | Rubin/Saphir/Smaragd/Feuerrot/Blattgrün | Game Boy Advanced | Ja, trivial |
| 4 | Diamant/Perle/Platin/HeartGold/SoulSilber | Nintendo DS | Ja, braucht ein anständiges Gerät |
| 5 5 | Schwarz/Weiß/Schwarz/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/Weiß/ | Nintendo DS | Ja, braucht ein anständiges Gerät |
| 6 vorwärts | X/Y, ORAS, Sonne/Mond, Schwert/Schild, BDSP, Scharlachrot/Violett | 3DS/Switch | Keine tragfähige Option |

In der Praxis umfasst das Telefonspiel die Generationen 1 bis 5, die bequem die am meisten in Erinnerung gebliebenen Einträge enthalten. Generation 6 und später hat keinen praktischen Emulationspfad auf Telefonen: Das ursprüngliche Citra-Projekt wurde aus rechtlichen Gründen heruntergefahren, und seine Gabeln sind von geringem Nutzen für mobile Hardware. Kaufen Sie echte Hardware oder verwenden Sie offizielle Kanäle für diese.

## 2. Hintergrund

### 2.1 Standalone Emulatoren vs. Kerne

- **Standalone-Emulatoren** decken jeweils ein System ab (z. B. My Boy! nur GBA).
- **Frontend + Core-Architektur**, die von RetroArch entwickelt wurde, trennt die App-Shell vom Emulationscode. Cores (Libretro-Standard) Plug-In pro System: mGBA für GBA, MelonDS für NDS und so weiter.

### 2.2 ROMs, Saves und BIOS

- **ROMs**: Spielbilder nach Plattform — `.gb` / `.gbc` für GB / GBC, `.gba` für GBA, `.nds` für NDS (viele Emulatoren lesen Archive direkt).
- **In-Game speichert **: geschrieben vom Spiel selbst, einfache Binärdateien. GB verwendet 8KB / 32KB (Gold / Silver mit RTC verwenden die 32KB-Variante), GBA üblicherweise 64KB / 128KB (Emerald verwendet 128KB Flash), NDS variiert je nach Spiel. Standalone-Emulatoren speichern sie als `.sav` ; RetroArch verwendet `.srm` . Die beiden Austausche in den meisten Fällen (ein Umname genügt); Größenunterschiede benötigen Konvertierungswerkzeuge.
- **Speicherzustände**: Vollständige Maschinen-Snapshots (SRAM + CPU + VRAM), die zu einem Emulatorkern gehören und nicht über Kerne hinweg portabel sind.
- **BIOS**: GB/GBC/GBA-Emulation liefert in der Regel einen Open-Source-Ersatz oder funktioniert ohne. Einige NDS-Cores benötigen ein offizielles BIOS (dumpen es von Ihrer eigenen Konsole).

### 2.3 Gemeinsame Merkmale

- ** Schneller Vorwärtsgang**: 2x–16x Geschwindigkeit zum Auslassen von Dialogen, Schlupf und Schleifen.
- **Cheat-Codes**: GameShark, Action Replay und CodeBreaker-Formate, die alle weit verbreitet sind. Codes sind an die genaue Spielrevision gebunden – japanische, US-amerikanische und gepatchte/übersetzte Veröffentlichungen benötigen jeweils eigene Codes.
- **Shaders / Filter**: Ganzzahl-Skalierung für scharfe Pixel; LCD-Raster und CRT-Shader erstellen Periodenbildschirm-Looks.
- **Input-Mapping**: virtuelles Tastenlayout, Größe und Opazität sind anpassbar; physische Controller sind auf jede Taste zuzuordnen.

## 3. Android-Emulatoren

Android hat das tiefste Emulator-Ökosystem.

### 3.1 GB / GBC

| Emulator | Art der Art | Anmerkungen |
|---|---|---|
| Pizza Boy GBC | Standalone | Beste Kompatibilität und Filteroptionen; kostenlose Version ist vollständig, bezahlt fügt hochpräzise Filter hinzu |
| Lemuroid | Vorderteil | libretro-basiert, deckt GB / GBC / GBA / NDS ab, kostenlos und werbefrei mit Null-Setup |
| RetroArchiv | Vorderteil | Gambatte und SameBoy Kerne sind die genauesten; viele Einstellungen, Anzüge Basteln |
| GBC.emu / Mein alter Junge! | Standalone | Langjährige bezahlte Optionen, keine Werbung |

### 3.2 GBA

| Emulator | Art der Art | Anmerkungen |
|---|---|---|
| Mein Junge! | Standalone | Der am häufigsten verwendete GBA-Emulator; kostenlos mit Anzeigen, bezahlt entfernt Anzeigen und schaltet alles frei |
| Pizza Boy GBA | Standalone | Schwester-App zu Pizza Boy GBC, reiche Video-Optionen |
| GBA.emu | Standalone | Alte zuverlässige bezahlte Option |
| Lemuroid | Vorderteil | Gleiches wie 3.1 |
| RetroArchiv | Vorderteil | Kerne: mGBA (Genauigkeit), gpSP (Geschwindigkeit), VBA-M |

### 3.3 NDS

| Emulator | Art der Art | Anmerkungen |
|---|---|---|
| DraStic | Standalone | Der De-facto-Standard für NDS auf Telefonen; günstige bezahlte App, jahrelange stetige Updates, starke Frame-Rate-Optimierung |
| Lemuroid | Vorderteil | Bundles DeSmuME / MelonDS Kerne; die freie Route Wahl, aber anspruchsvoll auf dem SoC |
| RetroArchiv | Vorderteil | Der MelonDS-Core unterstützt die Wi-Fi-Emulation, obwohl die Einrichtung auf Telefonen beteiligt ist |

Der NDS hat zwei Bildschirme; hält ein Telefon in Porträtkarten natürlich auf "Top Screen + Touch Bottom Screen", die Pokémon Menü-gesteuert unteren Bildschirm passt. Landschaftsmodi abbilden den Touchscreen auf Tasten oder eine schwimmende Touch-Bereich.

### 3.4 Frontends und Bibliotheksmanagement

Für größere Sammlungen organisieren Frontends ROM-Bibliotheken mit Cover-Art:

- **Daijishō**: Poliertes Interface, automatisches Metadaten-Scraping.
- **Pegasus**: Open Source, flexibles Theming.
- **DIG**: Veteranen-Frontend mit Auto-Scan-Verzeichnis.
- **Lemuroid**: Schiffe mit eigener Bibliotheksansicht; der Low-Effort-Standard.

### 3.5 Stärken und Schwächen

Stärken: vollständig offline; beste Kompatibilität und Funktionsumfang; Speichern sind einfache Dateien, die überall hin reisen; gute Controller-Unterstützung.

Schwächen: Sie liefern Ihre eigenen ROMs; Mehrere Generationen bedeuten ein oder zwei Apps; kostenlose Versionen tragen Anzeigen oder In-App-Käufe.

## 4. iOS-Emulatoren

Die iOS-Emulation durchlief drei Phasen: die frühe Ära des Enterprise-Zertifikats (Apps wurden zufällig widerrufen), die Lockerung der Richtlinien nach 2024, die Emulatoren in den App Store brachte, und das EU-Sideloading. Heute ist die Store-Version primär und das Sideloading des Fallbacks; Die Verfügbarkeit variiert je nach Region, also überprüfen Sie Ihre lokale Storefront.

### 4.1 Speicheroptionen

| Emulator | Anmerkungen |
|---|---|
| Delta | Der iOS-Standard, abgeleitet von GBA4iOS. Eine App deckt GB / GBC / GBA / NDS ab, mit Controller-Unterstützung, Multi-Slot-Speicherzuständen, Skins und Schnellvorlauf |
| RetroArchiv | Der offizielle libretro-client; gleiches core-lineup wie der desktop. |
| Weitere Standalone Apps | Erscheint in regionalen Schaufenstern; Bewertungen überprüfen |

### 4.2 Sideloading (für Regionen ohne Store-Zugang)

Sideloading installiert Apps außerhalb des App Store.

- **AltStore / SideStore**: Entwickler-Signatur basiert; Zertifikate dauern 7 Tage, mit automatisierter Neusignierung (SideStore re-signiert On-Device).
- **Xcode-Signierung**: Signieren Sie mit Ihrer eigenen Apple-ID über einen Mac; die am häufigsten verwendete Methode.
- **TrollStore-artige permanente Signaturen**: Verlassen Sie sich auf Exploits in bestimmten Betriebssystemversionen, gelten sie eng und sind hier nicht in Reichweite.

Die Ersteinrichtung dauert einen Computer und etwa eine halbe Stunde; der tägliche Gebrauch ist nicht betroffen.

### 4.3 Stärken und Schwächen

Stärken: Delta deckt jedes Zielsystem ab; Controller paaren sich sofort; Store Builds benötigen keine Signaturwartung.

Schwächen: Storefront-Verfügbarkeit schwankt mit der Richtlinie; Pre-A13-Geräte laufen NDS schlecht; ROM-Import geht durch die Files App Share Sheet und ist clunkier als Android; Sideloaded-Zertifikate müssen gepflegt werden.

## 5. Browserbasiertes Spielen

Nichts zu installieren: eine Seite öffnen und abspielen. Technisch gesehen laufen WebAssembly-kompilierte Emulatorkerne (meist EmulatorJS, das Libretro-Kerne umhüllt) lokal im Browser, während Spieldateien einströmen; speichert lokal bleiben oder in der Cloud.

Unter den Websites dieser Art ist die umfassendste Bibliothek und Erfahrung [PlayRetroHub](https://playretrohub.com):

- Zehntausende von eingebauten Spielen; Pokémon-Generationen 1-5 sind im Wesentlichen vollständig, in mehreren Sprachen, mit chinesischen ROMs bereit zu gehen
- Kein Download oder Installation; funktioniert auf iOS, Android, PC und Tablets in Mainstream-Browsern
- Web-Save-Status plus In-Game-Saves, Cloud-Synchronisierung unter einem Konto und Export speichern
- Touch-Steuerungen, Bluetooth-Controller, Tastaturen, sowie Gleichbild- und Heißsitz-Zwei-Spieler-Modi
- Spielseiten tragen Beschreibungen, Release-Infos und Cover-Art zum Surfen

### Stärken und Schwächen

Stärken: Null-Installation und Null-Konfiguration; minimale Speichernutzung; nahtlose geräteübergreifende Fortsetzung; ein Link ist alles, was man braucht, um ihn mit einem Freund zu teilen.

Schwächen: erfordert eine dauerhafte Netzwerkverbindung; hängt vom fortgesetzten Betrieb der Website ab, so dass der Export regelmäßig speichert; flache Anpassung (benutzerdefinierte Cheats und spezielle Patches) im Vergleich zu lokaler Emulation; etwas höhere Audiolatenz als native Emulatoren (unmerklich in rundenbasierten RPGs).

## 6. Streaming von einem PC

Das Telefon fungiert als Anzeige und Eingabe, während ein PC die Arbeit erledigt.

- **LAN-Streaming**: Sunshine (Open-Source-Server, PC-Seite) + Moonlight (Open-Source-Client, Telefonseite). In einem lokalen Netzwerk bleibt die Latenzzeit bei 1080p 60 fps bei bescheidenen Netzwerkkosten bei etwa 10 ms.
- **Remote-Streaming**: Überlagerungsnetzwerke (ZeroTier, Tailscale und ähnliches) setzen beide Geräte auf ein virtuelles LAN, dann verbindet sich Moonlight darüber. Qualität hängt von den Uplinks beider Enden ab; reduzieren Sie Bitrate und Auflösung nach Bedarf.

Streaming deckt auch die gesamte PC-Spielbibliothek ab, Pokémon beiseite. PC-seitige NDS-Emulation ist die leistungsfähigste (hochauflösendes Rendern, Shader, MelonDS Wi-Fi-Emulation), und Streaming bringt alles auf das Telefon.

Schwächen: der PC muss online und online bleiben; die Remote-Qualität hängt vom Netzwerk ab; die meisten Einstellungen der vier Routen.

## 7. Steuerungen und Zubehör

- **Telescopic Controller**: Das Telefon klemmt sich in der Mitte und nähert sich einem Handheld-Formfaktor. Das beste Gefühl für RPGs; fähige Optionen beginnen bei Einstiegspreisen.
- **Bluetooth-Controller**: Xbox / PlayStation / Switch Pro-Pads koppeln sich sowohl mit Android als auch mit iOS, die automatisch von Emulatoren erkannt werden.
- **Touch-Optimierung**: Jeder Mainstream-Emulator unterstützt benutzerdefiniertes Layout, Größe und Opazität für virtuelle Tasten. Portrait-Einhandspiel passt natürlich zu rundenbasierten Pokémon.

## 8. Pokémon-spezifische Probleme

### 8.1 Migration und Backup speichern

- In-Game-Saves (`.sav` / `.srm`) sind Standarddateien: Kopieren Sie sie zwischen Emulatoren, exportieren Sie sie von browserbasierten Websites und sichern Sie sie regelmäßig in Cloud-Speichern.
- `.sav` ↔ `.srm`: in der Regel die gleiche Datei mit einer anderen Erweiterung; Größenunterschiede (z. B. GBA 64KB vs 128KB) erfordern Konvertierungswerkzeuge.
- Fortgeschritten: Es gibt Hardware, um `.sav` in echte Patronen zurückzuschreiben (erfordert ein Blitzgerät und einen kompatiblen Warenkorb), was einen sicheren Austausch zwischen Emulation und echter Hardware ermöglicht.
- Generationsübergreifende Übertragung: Gen 3 → Gen 4 Linking (Pal Park) funktioniert in Dual-Emulation-Setups mit der GBA-Slot-Funktion des NDS (MelonDS unterstützt dies).

### 8.2 Echtzeituhr

Gold/Silber/Kristall und Smaragd haben Uhrenereignisse (Beerenwachstum, Gezeiten, Geschwister am Wochentag). Emulatoren benötigen RTC (Real-Time Clock), die mit Uhrdaten im Speicher aktiviert sind. Mainstream-Emulatoren unterstützen dies; gepatchte ROMs (z. B. alte ROM-Hacks mit entfernten Uhrenflecken) können sich unterschiedlich verhalten.

### 8.3 Handel und Kampf

Das schwächste Glied der Emulation, pro Plattform:

- **GB / GBC **: wenig Bedarf (nur eine Handvoll Gen 1 Handelsentwicklungen); keine praktische Telefonlösung, obwohl der BGB-Emulator über LAN auf dem PC verbunden ist.
- **GBA**: My Boy! unterstützt Bluetooth / Wi-Fi Link Play und kann Trade-Entwicklungen abschließen; die mGBA Desktop-App verbindet auch.
- **NDS**: MelonDS bietet Wi-Fi-Emulation auf dem Desktop mit aufwendiger Telefoneinrichtung. Gen 4/5-Handel stützte sich auf Nintendos jetzt geschlossene Online-Dienste; lokale drahtlose Emulation bleibt schwierig.
- **Browser-basierte Websites**: Einige bieten Server-vermittelte Multiplayer-Räume, einfacher als lokale Emulation und abhängig von der Implementierung der Website.
- **Praktische Beratung**: Wenn Handel und Kampf der Sinn sind, ist eine gebrauchte Konsole plus ein Flash-Wagen die vollständigste Antwort. Einzelspieler-Läufe können diesen Abschnitt völlig ignorieren.

### 8.4 Event Pokémon und Distributionen

Ältere mythische Pokémon (Mew, das Lugia-Kristall-Ereignis, Jirachi und ähnliches) waren von physischen Verteilungen oder speziellen Peripheriegeräten (dem E-Reader und Freunden) abhängig. Emulation kann sie über Distributions-ROM-Patches nachbilden und Injektion speichern. Die Unterstützung variiert je nach Emulator; die Desktop-Toolchain ist am ausgereiftesten, wobei das Telefon spielt, was auch immer gespeichert wird.

### 8.5 Übersetzungen und ROM-Hacks

- **Offizielles Chinesisch**: Pokémon bekamen offizielles Chinesisch nur ab Generation 7 (Sonne/Mond). Die Generationen 1-5 existieren als Fan-Übersetzungen. Chinesische ROMs sind auf der oben genannten Browserseite vorinstalliert; die lokale Nutzung erfordert, dass sie selbst beschafft werden.
- **Bemerkenswerte Hacks**: Die Chinesen sind unter anderem 究极绿宝石 (Ultimate Emerald) und 漆黑uous魅影 (Pitch Black); englischsprachige Schwergewichte sind Radical Red, Unbound und Glazed. Fast alle sind auf FireRed / LeafGreen / Emerald aufgebaut und laufen direkt in GBA-Emulatoren.
- **Patching**: Hacks werden als IPS / UPS-Patches auf ein sauberes ROM mit einem Tool wie Flips aufgetragen. Hack-Saves sind unabhängig von den Saves des Basisspiels und Cheat-Codes müssen aus der eigenen Codeliste des Hacks stammen.

### 8.6 Cheat Formate und Versionen

- Formate: GameShark (GS), Action Replay (AR), CodeBreaker (CB); Mainstream-Emulatoren akzeptieren alle drei.
- Versionsbindung: Codes passen zur Regionsrevision des Spiels. Verwenden Sie die Codes, die mit der Version übereinstimmen, auf der Ihre Übersetzung basiert; falsche Codes bewirken nichts oder beschädigen Speicher.
- Gewohnheit: Sichern Sie das Speichern, bevor Sie Codes aktivieren; Artencodes folgen der internen Indexreihenfolge jedes Spiels.

## 9. Vergleich und Empfehlungen

| Dimension | Android lokal | iOS lokal | Browser | PC Streaming |
|---|---|---|---|---|
| Einrichtungsaufwand | Installieren Sie 1–2 Apps | Installieren Sie 1 App (oder Sideload) | Keine | Höchste; PC-seitige Konfiguration |
| Netzwerk erforderlich | Nein | Nein | kontinuierlich | LAN- oder Overlay-Netzwerk |
| Offline-Nutzung | Ja | Ja | Nein | Ja im LAN |
| Portabilität sichern | voll | voll | Exportierbar, standortabhängig | Folgen Sie dem PC-Emulator |
| Höchstgrenze | Hoch (Cheats, Shader, Link) | High (Delta macht alles) | Medium (untersuchte Grundlagen) | Höchste (voller PC-Power) |
| Leistungsanforderungen | Mittel | Medium (NDS bevorzugt neuere Chips) | niedrig | Low (PC macht die Arbeit) |
| Am besten für | Android-Spieler auf Langstrecke | iPhone-Nutzer | Casual Replay, geliehene Geräte, Multi-Device Switching | Bestehende PC-Setups |

## 10. FAQ

**Ist Emulation legal?**
Emulatoren sind legal. ROMs und BIOS-Dateien sind urheberrechtlich geschützt; verwenden Sie nur Dateien, die von Kopien, die Sie besitzen, abgeladen wurden.

**Wie geht es NDS Pokémon auf einem Telefon?**
Portrait-Orientierung erstellt das Dual-Screen-Layout und der Touch-gesteuerte untere Bildschirm fühlt sich nativ an; HeartGold / SoulSilver sind die herausragenden Gen 4-Einträge auf dem Handy. Gen 5 lehnt sich weniger auf dem Touchscreen ab und läuft auch gut. Flaggschiff-Chips halten die Vollbildraten durchweg; Mittelklasse-Chips bevorzugen DraStic oder niedrigere Einstellungen.

**Kann die Synchronisation zwischen Android, iPhone und PC gespeichert werden?**
Ja. In-Game-Speicherungen sind Standarddateien, die von jedem Emulator gelesen werden können. Zeigen Sie das Speicherverzeichnis jedes Geräts auf einen in der Cloud synchronisierten Ordner und vermeiden Sie es, zwei Geräte gleichzeitig auszuführen.

**Browserplay vs. lokale Emulation: Was sieht besser aus? **
Lokale Emulation führt leicht, vor allem in der Audiolatenz und Shaderfreiheit. Die WebAssembly-Cores sind pixelgenau; rundenbasierte RPGs zeigen keinen wahrnehmbaren Bildunterschied.

**Berührungskontrollen fühlen sich schlecht an - was nun? **
Rundenbasierte RPGs verlangen fast nichts von der Steuerung, und virtuelle Tasten kosten wenig zu lernen. Wenn es Sie immer noch stört, beseitigt ein Einstiegs-Teleskop-Controller das Problem vollständig.

## 11. Rechtliche Anmerkungen

- Emulator-software ist legal; dieser artikel weist auf keine rom-quellen hin.
- Dumpen Sie Ihre Spiele von Kopien, die Sie legal besitzen.
- Hack-Patches sind in der Regel verteilbar (ursprüngliche Assets nur) und enthalten nur die Änderungsdaten - wenden Sie sie auf Ihr eigenes sauberes ROM an.
- Kaufen Sie Emulator kostenpflichtige Versionen über offizielle Kanäle, um die Entwicklung zu unterstützen.

---

Themen und PRs mit neuen Optionen, Emulatorentwicklungen oder Korrekturen sind willkommen.
