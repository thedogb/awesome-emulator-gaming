# Pokémon spellen op uw telefoon: Een vergelijking van elke aanpak

**Talen**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Nederlands** | [More languages](../README.md#languages)

Een verzameling en vergelijking van de huidige opties voor het uitvoeren van Pokémon games (Generaties 1

**Talen**: [中文](phone-pokemon-emulation.md) **Engels**

## Inhoud

- [1. Scope: welke games draaien op een telefoon](#1-scope-welke-games-draaien-op-een-telefoon)
- [2. Achtergrond](#2-achtergrond)
- [3. Android-emulatoren](#3-android-emulatoren)
- [4. iOS-emulatoren](#4-ios-emulatoren)
- [5. Op browser gebaseerde afspelen](#5-op-browser-gebaseerde-afspelen)
- [6. Streaming van een PC](#6-streaming-van-een-pc)
- [7. Controllers en accessoires](#7-controllers-en-accessoires)
- [8. Pokémon-specifieke kwesties](#8-pokémon-specifieke-kwesties)
- [9. Vergelijking en aanbevelingen](#9-vergelijking-en-aanbevelingen)
- [10. FAQ](#10-faq)
- [11. Juridische notities](#11-juridische-notities)

## 1. Scope: welke games draaien op een telefoon

| Generatie | Hoofdreeks | Oorspronkelijk platform | - Met een telefoon? |
|---|---|---|---|
| 1 | Rood / groen / blauw / geel | Speljongen | Ja, triviaal. |
| 2 | Goud / Zilver / kristal | Kleur speljongen | Ja, triviaal. |
| 3 | Ruby / Saffier / Emerald / FireRed / LeafGreen | Game Boy Advance | Ja, triviaal. |
| 4 | Diamant / Pearl / Platinum / HeartGold / SoulSilver | Nintendo DS | Ja, heeft een fatsoenlijk apparaat nodig. |
| 5 | Zwart / wit / zwart 2 / wit 2 | Nintendo DS | Ja, heeft een fatsoenlijk apparaat nodig. |
| 6 verder | X/Y, ORAS, Zon/Maan, Zwaard/Shield, BDSP, Scarlet/Violet | 3DS / Switch | Geen levensvatbare optie |

In de praktijk, telefoonspel covers Generaties 1 tot en met 5, die gemakkelijk de meest liefelijk herinnerde items omvat. Generatie 6 en later heeft geen praktische emulatie pad op telefoons: het originele Citra project gesloten om juridische redenen, en de vorken zijn van weinig nut op mobiele hardware. Koop echte hardware of gebruik officiële kanalen voor die.

## 2. Achtergrond

### 2.1 Standalone emulatoren vs. cores

- **Standalone emulatoren** hebben elk één systeem (bijvoorbeeld My Boy! doet alleen GBA).
- **Frontend + core architecture**, pionier van RetroArch, splitst de app shell van de emulatie code. Cores (libretro standaard) plug in per systeem: mGBA voor GBA, MelondS voor NDS, enzovoort.

### 2.2 ROM's, opslaan en BIOS

- **ROMs**: game images by platform
- **In-game slaat**: geschreven door het spel zelf, eenvoudige binaire bestanden. GB gebruikt 8KB / 32KB (Goud/Zilver met RTC gebruik maken van de 32KB variant), GBA vaak 64KB / 128KB (Emerald maakt gebruik van 128KB flitser), NDS varieert per spel. Standalone emulatoren slaan ze op als `.sav`; RetroArch maakt gebruik van `.srm` . De twee interchange in de meeste gevallen (een hernaam volstaat); grootte mismatches hebben conversie tools nodig.
- **Save states**: volledige machine snapshots (SRAM + CPU + VRAM) genomen op elk moment. Ze behoren tot een emulator kern en zijn niet draagbaar over kernen.
- **BIOS**: GB/GBC/GBA emulatie verstuurt doorgaans een open-source vervanging of werkt zonder. Sommige NDS cores vereisen een officiële BIOS (dump het van uw eigen console).

### 2.3 Gemeenschappelijke kenmerken

- **Fast-forward**: 2×
- **Cheat codes**: GameShark, Action Replay, en CodeBreaker formaten, alle breed ondersteund. Codes zijn gebonden aan de exacte spel revisie . . Japans, VS, en gepatchte / vertaalde releases elk hebben hun eigen codes.
- **Shaders / filters**: integer schalen voor scherpe pixels; LCD-raster en CRT-shaders opnieuw maken periode scherm looks.
- **Input mapping**: virtuele knopindeling, grootte en dekking zijn aanpasbaar; fysieke controllers kaart op elke knop.

## 3. Android-emulatoren

Android heeft het diepste emulator ecosysteem.

### 3,1 GB / GBC

| Emulator | Type | Opmerkingen |
|---|---|---|
| Pizza Boy GBC | Standalone | Beste compatibiliteit en filteropties; gratis versie is voltooid, betaald voegt high-precisie filters |
| Lemuroid | Frontend | libretro-gebaseerde, dekt GB/GBC/GBA/NDS, vrij en ad-free met nul setup |
| RetroArch | Frontend | Gambatte en SameBoy cores zijn de meest accurate; veel instellingen, geschikt voor knutselen |
| GBC.emu / My OldBoy! | Standalone | Lang bestaande betaalde opties, geen advertenties |

### 3.2 GBA

| Emulator | Type | Opmerkingen |
|---|---|---|
| Mijn jongen! | Standalone | De meest gebruikte GBA emulator; gratis met advertenties, betaalde verwijdert advertenties en ontgrendelt alles |
| Pizza Boy GBA | Standalone | Zuster app naar Pizza Boy GBC, rijke video-opties |
| GBA.emu | Standalone | Oude betrouwbare betaalde optie |
| Lemuroid | Frontend | Zelfde als 3.1 |
| RetroArch | Frontend | Kernen: mGBA (nauwkeurigheid), gpSP (snelheid), VBA-M |

### 3.3 NDS

| Emulator | Type | Opmerkingen |
|---|---|---|
| DraStic | Standalone | De facto standaard voor NDS op telefoons; goedkope betaalde app, jaren van constante updates, sterke frame-snelheid optimalisatie |
| Lemuroid | Frontend | Bundels DeSmuME / MelondS cores; de vrije route keuze, maar veeleisend op de SoC |
| RetroArch | Frontend | De Melonds kern ondersteunt Wi-Fi emulatie, hoewel setup op telefoons is betrokken |

De NDS heeft twee schermen; een telefoon in portretkaarten houden is natuurlijk een "top screen + touch bottom screen," die past bij het menugestuurde onderscherm van Pokémon. Landschapsmodi in kaart brengen het touch screen naar knoppen of een drijvend touch gebied.

### 3.4 Frontends en bibliotheekbeheer

Voor grotere collecties organiseren frontends ROM bibliotheken met cover art:

- **Daijishō**: gepolijste interface, automatische metadata schrapen.
- **Pegasus**: open source, flexibele zeping.
- **DIG**: veteranen frontend met directory auto-scan.
- **Lemuroid**: schepen met eigen bibliotheekweergave; de standaard standaard voor laagwerk.

### 3.5 Sterke en zwakke punten

Sterke punten: volledig offline; beste compatibiliteit en functie ingesteld; opslaan zijn gewone bestanden die overal heen reizen; goede ondersteuning voor controller.

Zwakke punten: u levert uw eigen ROM's; meerdere generaties betekenen één of twee apps; gratis versies dragen advertenties of aankopen in apps.

## 4. iOS-emulatoren

iOS emulatie ging door drie fasen: het tijdperk van het vroege enterprise-certificaat (apps ingetrokken willekeurig), de na-2024 beleid ontspanning die emulatoren naar de App Store, en EU sideloading bracht. Vandaag de winkel versie is primaire en sideloaden van de terugval; beschikbaarheid varieert per regio, dus controleer uw lokale winkelfront.

### 4.1 Opties opslaan

| Emulator | Opmerkingen |
|---|---|
| Delta | De iOS standaard, die afdaalt van GBA4iOS. Eén app dekt GB / GBC / GBA / NDS, met controller ondersteuning, multi-slot opslaan staten, skins, en fast-forward |
| RetroArch | De officiële libretro client; dezelfde core line-up als het bureaublad |
| Andere standalone-apps | Verschijnen in regionale winkels; kijk op ratings |

### 4.2 Sideload (voor regio's zonder toegang tot de winkel)

Sideloading installeert apps buiten de App Store. Drie gemeenschappelijke routes:

- **AltStore / SideStore**: ontwikkelaar-signature gebaseerd; certificaten duren 7 dagen, met automatische herondertekening (SideStore hertekent op het apparaat).
- **Xcode ondertekening**: teken met je eigen Apple ID via een Mac; de meest by-the-book methode.
- **TrollStore-stijl permanente handtekeningen**: vertrouwen op exploits in specifieke OS-versies, smal toepassen, en zijn hier buiten de scope.

De eerste installatie duurt een computer en ongeveer een half uur; het dagelijkse gebruik wordt niet beïnvloed.

### 4.3 Sterke en zwakke punten

Sterke punten: Delta alleen dekt elk doelsysteem; controllers paar onmiddellijk; winkelbouw hoeft geen handtekening onderhoud.

Zwakke punten: storefront beschikbaarheid fluctueert met het beleid; pre-A13 apparaten draaien NDS slecht; ROM import gaat door de app van de bestanden app share sheet en is clunkier dan Android; sideloaded certificaten moeten worden onderhouden.

## 5. Op browser gebaseerde afspelen

Niets te installeren: open een pagina en speel. Technisch gesproken, WebAssembly-compiled emulator cores (meestal EmulatorJS, die wikkelt libretro cores) lokaal in de browser terwijl game bestanden streamen in; slaat lokaal of in de cloud.

Onder deze sites, de meest complete bibliotheek en ervaring is [PlayRetroHub](https://playretrohub.com):

- Tienduizenden ingebouwde spellen; Pokémon Generations 1
- Geen download of installatie; werkt op iOS, Android, PC, en tablets in mainstream browsers
- Web slaat staten op plus in-game slaat op, cloud synchroniseert onder een account en slaat export op
- Touch controllers, Bluetooth controllers, toetsenborden, plus hetzelfde scherm en hot-seat twee-speler modi
- Spelpagina's bevatten beschrijvingen, release info, en cover kunst voor het bladeren

### Sterke en zwakke punten

Sterke punten: nul installatie en nul configuratie; minimaal opslaggebruik; naadloze cross-device voortzetting; een link is alles wat nodig is om te delen met een vriend.

Zwakheden: vereist een aanhoudende netwerkverbinding; hangt af van de voortzetting van de site, dus export slaat regelmatig op; ondiepe aanpassing (custome cheats en speciale patches) in vergelijking met lokale emulatie; iets hogere geluidslatentie dan inheemse emulatoren (onwaarneembaar in turn-based RPG's).

## 6. Streaming van een PC

De telefoon fungeert als display en invoer terwijl een PC het werk doet. Geschikt voor gebruikers die al een PC emulatie setup.

- **LAN streaming**: Sunshine (open-source server, PC side) + Moonlight (open-source client, telefoon side). Op een lokaal netwerk, latency blijft ongeveer 10 ms met 1080p 60 fps tegen bescheiden netwerkkosten.
- **Remote streaming**: overlay netwerken (ZeroTier, Tailscale, en soortgelijke) zetten beide apparaten op één virtueel LAN, dan Moonlight verbindt er overheen. Kwaliteit hangt af van beide uiteinden uplinks; verminderen bitrate en resolutie als nodig.

Streaming omvat ook de hele PC game bibliotheek, Pokémon terzijde. PC-side NDS emulatie is de meest capabele (hoge resolutie rendering, shaders, Melonds Wi-Fi emulatie), en streaming brengt alles naar de telefoon.

Zwakke punten: de PC moet op en online blijven; de afstandskwaliteit hangt af van het netwerk; de meeste opzet van de vier routes.

## 7. Controllers en accessoires

- **Telescopische controllers**: de telefoonklemmen in het midden, naderen een handheld vormfactor. De beste gevoel voor RPG's; capable opties beginnen rond entry-level prijzen.
- **Bluetooth controllers**: Xbox / PlayStation / Switch Pro pads koppelen met zowel Android als iOS, automatisch herkend door emulatoren.
- **Touch optimalisatie**: elke mainstream emulator ondersteunt aangepaste lay-out, grootte en dekking voor virtuele knoppen. Portret met één hand past natuurlijk bij turn-based Pokémon.

## 8. Pokémon-specifieke kwesties

### 8.1 Bespaar migratie en back-up

- In-game slaat (`.sav` / `.srm`) zijn standaard bestanden: kopieer ze tussen emulatoren, exporteer ze van browser-gebaseerde sites, en back-up ze regelmatig naar cloudopslag.
- `.sav` ↔ `.srm`: meestal hetzelfde bestand met een andere extensie; grootte mismatches (bijv. GBA 64KB vs 128KB) oproep voor conversie tools.
- Geavanceerd: hardware bestaat om `.sav` terug te schrijven in echte cartridges (heeft een knipperapparaat en een compatibele winkelwagen nodig), waardoor save uitwisseling tussen emulatie en echte hardware mogelijk is.
- Cross-generation transfer: Gen 3 → Gen 4 koppeling (Pal Park) werkt in dual-emulatie setups met behulp van de GBA slot functie van de NDS (MelonDS ondersteunt dit).

### 8.2 Realtime klok

Goud / Zilver / Crystal en Emerald hebben klok gebeurtenissen (bessengroei, getijden, dag-van-week broers en zussen). Emulatoren hebben RTC (Real-Time Clock) ingeschakeld met klokgegevens in de opslag. Mainstream emulators ondersteunen dit; gepatchte ROM's (bijv. oude ROM hacks met klok patches verwijderd) kunnen zich anders gedragen.

### 8.3 Handel en strijd

De zwakste schakel van emulatie, per platform:

- **GB / GBC**: weinig behoefte (slechts een handvol van de handel evoluties van Gen 1); geen praktische telefoonoplossing, hoewel de BGB emulator via LAN op PC verbindt.
- **GBA**: My Boy! ondersteunt Bluetooth / Wi-Fi link play en kan de evolutie van de handel beëindigen; de mGBA desktop app schakelt ook. Stabiliteit varieert met netwerken van beide zijden.
- **NDS**: MelondS biedt Wi-Fi emulatie op desktop, met betrokken telefoon setup. Gen 4/5 trading leunde op Nintendo's nu gesloten online diensten; lokale draadloze emulatie blijft moeilijk.
- **Browser-gebaseerde sites**: sommige bieden server-gebrokerde multiplayer rooms, eenvoudiger dan lokale emulatie en afhankelijk van de implementatie van de site.
- **Praktisch advies**: als handel en vechten het punt zijn, is een gebruikte console plus een flitswagen het meest complete antwoord. Singleplayer-runs kunnen dit gedeelte volledig negeren.

### 8.4 Evenement Pokémon en distributies

Oudere mythische Pokémon (Mew, de Lugia kristal gebeurtenis, Jirachi, en soortgelijke) afhankelijk van fysieke distributies of speciale randapparatuur (de e-Reader en vrienden). Emulatie kan ze namaken via distributie ROM patches en opslaan injectie. Ondersteuning varieert door emulator; de desktop toolchain is de meest volwassen, met de telefoon spelen wat opslaan komt uit.

### 8.5 Vertalingen en ROM hacks

- **Officieel Chinees**: Pokémon kreeg officiële Chinees alleen van Generation 7 (Sun/Moon). Generaties 1
- **Belangrijkste hacks**: Chinese-community standouts omvatten
- **Patching**: hackt schip als IPS / UPS patches toegepast op een schone ROM met een hulpmiddel zoals Flips. Hack saves zijn onafhankelijk van de basis spel's opslaan, en cheat codes moeten afkomstig zijn van de hack eigen codelijst.

### 8.6 Bedriegsformaten en versies

- Formaten: GameShark (GS), Action Replay (AR), CodeBreaker (CB); mainstream emulators accepteren alle drie.
- Versiebinding: codes komen overeen met de regiorevisie van het spel. Gebruik de codes die overeenkomen met welke versie uw vertaling is gebaseerd op; verkeerde codes doen niets of corrupt opslaan.
- Gewoonte: back-up van de opslaan voordat codes; soortencodes volgen de interne index van elk spel ordenen.

## 9. Vergelijking en aanbevelingen

| Dimensie | Android lokaal | iOS lokaal | Browser | PC-streaming |
|---|---|---|---|---|
| Instellen | Installeer 1 | Installeer 1 app (of sideload) | Geen | Hoogste; PC-kant configuratie |
| Netwerk vereist | Nee | Nee | Continu | LAN of overlay netwerk |
| Offline gebruik | Ja. | Ja. | Nee | Ja op LAN |
| Portabiliteit opslaan | Vol | Vol | Exporteerbaar, site-afhankelijk | Volgt de PC emulator |
| Eigenschappenplafond | Hoog (geld, shaders, link) | Hoog (Delta doet het allemaal) | Middelgroot (onder de basis vallende) | Hoogste (volledige PC vermogen) |
| Prestatievereisten | Middel | Middel (NDS is voor nieuwere chips) | Laag | Laag (PC doet het werk) |
| Beste voor | Android spelers in voor de lange termijn | iPhone-gebruikers | Casual replay, geleende apparaten, multi-apparaat schakelen | Bestaande PC-instellingen |

## 10. FAQ

**Is emulatie legaal?**
Emulators zijn legaal. ROM's en BIOS-bestanden zijn auteursrechtelijk beschermd; gebruik alleen bestanden die gedumpt zijn van kopieën die u bezit.

**Hoe is NDS Pokémon op een telefoon?**
Portretoriëntatie herschept de dual-screen lay-out en het touch-driven lager scherm voelt native; HeartGold/SoulSilver zijn de opvallende Gen 4 ingangen op mobiele. Gen 5 leunt minder op het touchscreen en ook goed loopt. Flagship chips houden volledige framesnelheden in het algemeen; mid-range chips voorkeur DraStic of lagere instellingen.

**Kan synchronisatie tussen Android, iPhone en PC worden opgeslagen?**
Ja. In-game-spaart zijn standaard bestanden leesbaar door elke emulator. Richt de opslagmap van elk apparaat op één cloud-gesynchroniseerde map, en vermijd het uitvoeren van twee apparaten in een keer.

**Browser play vs. locale emulatie: wat ziet er beter uit?**
Lokale emulatie leidt enigszins, meestal in audio latency en shader vrijheid. De WebAssembly cores zijn pixel-accurate; draai-gebaseerde RPG's laten geen merkbaar verschil in beeld zien.

**Touch controls feel bad
Turn-based RPG's vereisen bijna niets van de bediening, en virtuele knoppen kosten weinig om te leren. Als het je nog steeds stoort, een instap-niveau telescopische controller verwijdert het probleem volledig.

## 11. Juridische notities

- Emulator software is legaal; dit artikel wijst op geen ROM bronnen.
- Dump je spellen van kopieën die je legaal bezit.
- Hack patches zijn over het algemeen distribueerbaar (alleen originele activa) en bevatten alleen de wijzigingsgegevens .
- Koop emulator betaalde versies via officiële kanalen om ontwikkeling te ondersteunen.

---

Dit artikel wordt in de loop der tijd gehandhaafd. Problemen en PR's met nieuwe opties, emulatorontwikkelingen of correcties zijn welkom.
