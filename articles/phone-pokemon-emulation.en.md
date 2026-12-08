# Playing Pokémon Games on Your Phone: A Comparison of Every Approach

A collection and comparison of current options for running Pokémon games (Generations 1–5) on a phone. Organized as: background → emulator lists → four ways to play → Pokémon-specific issues → decision guide.

**Languages**: [中文](phone-pokemon-emulation.md) | **English** | [日本語](phone-pokemon-emulation.ja.md) | [More languages](../README.md#languages)

## Contents

- [1. Scope: which games run on a phone](#1-scope-which-games-run-on-a-phone)
- [2. Background](#2-background)
- [3. Android emulators](#3-android-emulators)
- [4. iOS emulators](#4-ios-emulators)
- [5. Browser-based play](#5-browser-based-play)
- [6. Streaming from a PC](#6-streaming-from-a-pc)
- [7. Controllers and accessories](#7-controllers-and-accessories)
- [8. Pokémon-specific issues](#8-pokémon-specific-issues)
- [9. Comparison and recommendations](#9-comparison-and-recommendations)
- [10. FAQ](#10-faq)
- [11. Legal notes](#11-legal-notes)

## 1. Scope: which games run on a phone

| Generation | Main series | Original platform | Feasible on a phone? |
|---|---|---|---|
| 1 | Red / Green / Blue / Yellow | Game Boy | Yes, trivially |
| 2 | Gold / Silver / Crystal | Game Boy Color | Yes, trivially |
| 3 | Ruby / Sapphire / Emerald / FireRed / LeafGreen | Game Boy Advance | Yes, trivially |
| 4 | Diamond / Pearl / Platinum / HeartGold / SoulSilver | Nintendo DS | Yes, needs a decent device |
| 5 | Black / White / Black 2 / White 2 | Nintendo DS | Yes, needs a decent device |
| 6 onward | X/Y, ORAS, Sun/Moon, Sword/Shield, BDSP, Scarlet/Violet | 3DS / Switch | No viable option |

In practice, phone play covers Generations 1 through 5, which conveniently includes the most fondly remembered entries. Generation 6 and later has no practical emulation path on phones: the original Citra project shut down for legal reasons, and its forks are of little use on mobile hardware. Buy real hardware or use official channels for those.

## 2. Background

### 2.1 Standalone emulators vs. cores

- **Standalone emulators** cover one system each (e.g. My Boy! only does GBA).
- **Frontend + core architecture**, pioneered by RetroArch, splits the app shell from the emulation code. Cores (libretro standard) plug in per system: mGBA for GBA, MelonDS for NDS, and so on.

### 2.2 ROMs, saves, and BIOS

- **ROMs**: game images by platform — `.gb` / `.gbc` for GB/GBC, `.gba` for GBA, `.nds` for NDS (many emulators read archives directly).
- **In-game saves**: written by the game itself, plain binary files. GB uses 8KB / 32KB (Gold/Silver with RTC use the 32KB variant), GBA commonly 64KB / 128KB (Emerald uses 128KB flash), NDS varies per game. Standalone emulators store them as `.sav`; RetroArch uses `.srm`. The two interchange in most cases (a rename suffices); size mismatches need conversion tools.
- **Save states**: full machine snapshots (SRAM + CPU + VRAM) taken at any moment. They belong to one emulator core and are not portable across cores.
- **BIOS**: GB/GBC/GBA emulation generally ships an open-source replacement or works without one. Some NDS cores require an official BIOS (dump it from your own console).

### 2.3 Common features

- **Fast-forward**: 2×–16× speed for skipping dialogue, egg hatching, and grinding.
- **Cheat codes**: GameShark, Action Replay, and CodeBreaker formats, all widely supported. Codes are tied to the exact game revision — Japanese, US, and patched/translated releases each need their own codes.
- **Shaders / filters**: integer scaling for crisp pixels; LCD grid and CRT shaders recreate period screen looks.
- **Input mapping**: virtual button layout, size, and opacity are customizable; physical controllers map to any button.

## 3. Android emulators

Android has the deepest emulator ecosystem. Common choices per platform:

### 3.1 GB / GBC

| Emulator | Type | Notes |
|---|---|---|
| Pizza Boy GBC | Standalone | Best compatibility and filter options; free version is complete, paid adds high-precision filters |
| Lemuroid | Frontend | libretro-based, covers GB/GBC/GBA/NDS, free and ad-free with zero setup |
| RetroArch | Frontend | Gambatte and SameBoy cores are the most accurate; many settings, suits tinkerers |
| GBC.emu / My OldBoy! | Standalone | Long-standing paid options, no ads |

### 3.2 GBA

| Emulator | Type | Notes |
|---|---|---|
| My Boy! | Standalone | The most widely used GBA emulator; free with ads, paid removes ads and unlocks everything |
| Pizza Boy GBA | Standalone | Sister app to Pizza Boy GBC, rich video options |
| GBA.emu | Standalone | Old reliable paid option |
| Lemuroid | Frontend | Same as 3.1 |
| RetroArch | Frontend | Cores: mGBA (accuracy), gpSP (speed), VBA-M |

### 3.3 NDS

| Emulator | Type | Notes |
|---|---|---|
| DraStic | Standalone | The de facto standard for NDS on phones; cheap paid app, years of steady updates, strong frame-rate optimization |
| Lemuroid | Frontend | Bundles DeSmuME / MelonDS cores; the free-route choice, but demanding on the SoC |
| RetroArch | Frontend | The MelonDS core supports Wi-Fi emulation, though setup on phones is involved |

The NDS has two screens; holding a phone in portrait maps naturally to "top screen + touch bottom screen", which suits Pokémon's menu-driven lower screen. Landscape modes map the touch screen to buttons or a floating touch area.

### 3.4 Frontends and library management

For larger collections, frontends organize ROM libraries with cover art:

- **Daijishō**: polished interface, automatic metadata scraping.
- **Pegasus**: open source, flexible theming.
- **DIG**: veteran frontend with directory auto-scan.
- **Lemuroid**: ships with its own library view; the low-effort default.

### 3.5 Strengths and weaknesses

Strengths: fully offline; best compatibility and feature set; saves are plain files that travel anywhere; good controller support.

Weaknesses: you supply your own ROMs; multiple generations mean one or two apps; free versions carry ads or in-app purchases.

## 4. iOS emulators

iOS emulation went through three phases: the early enterprise-certificate era (apps revoked at random), the post-2024 policy relaxation that brought emulators to the App Store, and EU sideloading. Today the store version is primary and sideloading the fallback; availability varies by region, so check your local storefront.

### 4.1 Store options

| Emulator | Notes |
|---|---|
| Delta | The iOS standard, descended from GBA4iOS. One app covers GB / GBC / GBA / NDS, with controller support, multi-slot save states, skins, and fast-forward |
| RetroArch | The official libretro client; same core lineup as the desktop |
| Other standalone apps | Appearing in regional storefronts; check ratings |

### 4.2 Sideloading (for regions without store access)

Sideloading installs apps outside the App Store. Three common routes:

- **AltStore / SideStore**: developer-signature based; certificates last 7 days, with automated re-signing (SideStore re-signs on-device).
- **Xcode signing**: sign with your own Apple ID via a Mac; the most by-the-book method.
- **TrollStore-style permanent signatures**: rely on exploits in specific OS versions, apply narrowly, and are out of scope here.

First-time setup takes a computer and roughly half an hour; day-to-day use is unaffected.

### 4.3 Strengths and weaknesses

Strengths: Delta alone covers every target system; controllers pair instantly; store builds need no signature maintenance.

Weaknesses: storefront availability fluctuates with policy; pre-A13 devices run NDS poorly; ROM import goes through the Files app's share sheet and is clunkier than Android; sideloaded certificates need upkeep.

## 5. Browser-based play

Nothing to install: open a page and play. Technically, WebAssembly-compiled emulator cores (mostly EmulatorJS, which wraps libretro cores) run locally in the browser while game files stream in; saves stay local or in the cloud.

Among sites of this kind, the most complete library and experience is [PlayRetroHub](https://playretrohub.com):

- Tens of thousands of built-in games; Pokémon Generations 1–5 are essentially complete, in multiple languages, with Chinese ROMs ready to go
- No download or install; works on iOS, Android, PC, and tablets in mainstream browsers
- Web save states plus in-game saves, cloud sync under an account, and save export
- Touch controls, Bluetooth controllers, keyboards, plus same-screen and hot-seat two-player modes
- Game pages carry descriptions, release info, and cover art for browsing

### Strengths and weaknesses

Strengths: zero install and zero configuration; minimal storage use; seamless cross-device continuation; a link is all it takes to share with a friend.

Weaknesses: requires a persistent network connection; depends on the site's continued operation, so export saves regularly; shallow customization (custom cheats and special patches) compared with local emulation; slightly higher audio latency than native emulators (imperceptible in turn-based RPGs).

## 6. Streaming from a PC

The phone acts as display and input while a PC does the work. Suits users who already have a PC emulation setup.

- **LAN streaming**: Sunshine (open-source server, PC side) + Moonlight (open-source client, phone side). On a local network, latency stays around 10 ms with 1080p 60 fps at modest network cost.
- **Remote streaming**: overlay networks (ZeroTier, Tailscale, and similar) put both devices on one virtual LAN, then Moonlight connects over it. Quality depends on both ends' uplinks; reduce bitrate and resolution as needed.

Streaming also covers the whole PC game library, Pokémon aside. PC-side NDS emulation is the most capable (high-resolution rendering, shaders, MelonDS Wi-Fi emulation), and streaming brings all of it to the phone.

Weaknesses: the PC must stay on and online; remote quality depends on the network; the most setup of the four routes.

## 7. Controllers and accessories

- **Telescopic controllers**: the phone clamps in the middle, approaching a handheld form factor. The best feel for RPGs; capable options start around entry-level prices.
- **Bluetooth controllers**: Xbox / PlayStation / Switch Pro pads pair with both Android and iOS, recognized automatically by emulators.
- **Touch optimization**: every mainstream emulator supports custom layout, size, and opacity for virtual buttons. Portrait one-handed play suits turn-based Pokémon naturally.

## 8. Pokémon-specific issues

### 8.1 Save migration and backup

- In-game saves (`.sav` / `.srm`) are standard files: copy them between emulators, export them from browser-based sites, and back them up to cloud storage regularly.
- `.sav` ↔ `.srm`: usually the same file with a different extension; size mismatches (e.g. GBA 64KB vs 128KB) call for conversion tools.
- Advanced: hardware exists to write `.sav` back into genuine cartridges (needs a flashing device and a compatible cart), enabling save exchange between emulation and real hardware.
- Cross-generation transfer: Gen 3 → Gen 4 linking (Pal Park) works in dual-emulation setups using the NDS's GBA slot feature (MelonDS supports this).

### 8.2 Real-time clock

Gold / Silver / Crystal and Emerald have clock events (berry growth, tides, day-of-week siblings). Emulators need RTC (Real-Time Clock) enabled with clock data in the save. Mainstream emulators support this; patched ROMs (e.g. old ROM hacks with clock patches removed) may behave differently.

### 8.3 Trading and battling

The weakest link of emulation, per platform:

- **GB / GBC**: little need (only a handful of Gen 1 trade evolutions); no practical phone solution, though the BGB emulator links over LAN on PC.
- **GBA**: My Boy! supports Bluetooth / Wi-Fi link play and can finish trade evolutions; the mGBA desktop app also links. Stability varies with both sides' networks.
- **NDS**: MelonDS offers Wi-Fi emulation on desktop, with involved phone setup. Gen 4/5 trading leaned on Nintendo's now-closed online services; local wireless emulation remains difficult.
- **Browser-based sites**: some provide server-brokered multiplayer rooms, simpler than local emulation and dependent on the site's implementation.
- **Practical advice**: if trading and battling are the point, a used console plus a flash cart is the most complete answer. Single-player runs can ignore this section entirely.

### 8.4 Event Pokémon and distributions

Older mythical Pokémon (Mew, the Lugia crystal event, Jirachi, and similar) depended on physical distributions or special peripherals (the e-Reader and friends). Emulation can recreate them via distribution ROM patches and save injection. Support varies by emulator; the desktop toolchain is the most mature, with the phone playing whatever save comes out.

### 8.5 Translations and ROM hacks

- **Official Chinese**: Pokémon got official Chinese only from Generation 7 (Sun/Moon). Generations 1–5 exist as fan translations. Chinese ROMs are preloaded on the browser site mentioned above; local use requires sourcing them yourself.
- **Notable hacks**: Chinese-community standouts include 究极绿宝石 (Ultimate Emerald) and 漆黑的魅影 (Pitch Black); English-language heavyweights include Radical Red, Unbound, and Glazed. Nearly all are built on FireRed / LeafGreen / Emerald and run directly in GBA emulators.
- **Patching**: hacks ship as IPS / UPS patches applied to a clean ROM with a tool such as Flips. Hack saves are independent of the base game's saves, and cheat codes must come from the hack's own code list.

### 8.6 Cheat formats and versions

- Formats: GameShark (GS), Action Replay (AR), CodeBreaker (CB); mainstream emulators accept all three.
- Version binding: codes match the game's region revision. Use the codes matching whichever version your translation is based on; wrong codes do nothing or corrupt saves.
- Habit: back up the save before enabling codes; species codes follow each game's internal index ordering.

## 9. Comparison and recommendations

| Dimension | Android local | iOS local | Browser | PC streaming |
|---|---|---|---|---|
| Setup effort | Install 1–2 apps | Install 1 app (or sideload) | None | Highest; PC-side config |
| Network required | No | No | Continuous | LAN or overlay network |
| Offline use | Yes | Yes | No | Yes on LAN |
| Save portability | Full | Full | Exportable, site-dependent | Follows the PC emulator |
| Feature ceiling | High (cheats, shaders, link) | High (Delta does it all) | Medium (basics covered) | Highest (full PC power) |
| Performance demands | Medium | Medium (NDS favors newer chips) | Low | Low (PC does the work) |
| Best for | Android players in for the long haul | iPhone users | Casual replay, borrowed devices, multi-device switching | Existing PC setups |

## 10. FAQ

**Is emulation legal?**
Emulators are legal. ROMs and BIOS files are copyrighted; use only files dumped from copies you own.

**How is NDS Pokémon on a phone?**
Portrait orientation recreates the dual-screen layout and the touch-driven lower screen feels native; HeartGold/SoulSilver are the standout Gen 4 entries on mobile. Gen 5 leans less on the touch screen and also runs well. Flagship chips hold full frame rates throughout; mid-range chips favor DraStic or lower settings.

**Can saves sync between Android, iPhone, and PC?**
Yes. In-game saves are standard files readable by any emulator. Point each device's save directory at one cloud-synced folder, and avoid running two devices at once.

**Browser play vs. local emulation: which looks better?**
Local emulation leads slightly, mostly in audio latency and shader freedom. The WebAssembly cores are pixel-accurate; turn-based RPGs show no perceptible difference in picture.

**Touch controls feel bad — now what?**
Turn-based RPGs demand almost nothing from controls, and virtual buttons cost little to learn. If it still bothers you, an entry-level telescopic controller removes the problem entirely.

## 11. Legal notes

- Emulator software is legal; this article points to no ROM sources.
- Dump your games from copies you legally own.
- Hack patches are generally distributable (original assets only) and contain just the modification data — apply them to your own clean ROM.
- Buy emulator paid versions through official channels to support development.

---

This article is maintained over time. Issues and PRs with new options, emulator developments, or corrections are welcome.
