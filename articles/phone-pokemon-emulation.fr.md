#  Jouer aux jeux Pokémon sur votre téléphone: une comparaison de chaque approche

**Langues**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Français** | [More languages](../README.md#languages)

Une collection et une comparaison des options actuelles pour exécuter des jeux Pokémon (Generations 1–5) sur un téléphone. Organisée comme : fond → émulateur liste → quatre façons de jouer → Pokémon-questions spécifiques → guide de décision.

**Langues**: [中文](phone-pokemon-emulation.md) , **Anglais** , [日本語](phone-pokemon-emulation.ja.md) , [More languages](../README.md#languages)

## Sommaire

- [1. Portée : quels jeux fonctionnent sur un téléphone](#1-portée-quels-jeux-fonctionnent-sur-un-téléphone)
- [2. Historique](#2-historique)
- [3. Emulateurs Android](#3-emulateurs-android)
- [4. Émulateurs iOS](#4-émulateurs-ios)
- [5. Jeu basé sur le navigateur](#5-jeu-basé-sur-le-navigateur)
- [6. Diffusion à partir d'un PC](#6-diffusion-à-partir-d-un-pc)
- [7. Contrôleurs et accessoires](#7-contrôleurs-et-accessoires)
- [8. Questions spécifiques à Pokémon](#8-questions-spécifiques-à-pokémon)
- [9. Comparaison et recommandations](#9-comparaison-et-recommandations)
- [10. FAQ](#10-faq)
- [11. Notes juridiques](#11-notes-juridiques)

## 1. Portée : quels jeux fonctionnent sur un téléphone

| Génération | Série principale | Plateforme originale | Faisable au téléphone ? |
|---|---|---|---|
| 1 | Rouge / Vert / Bleu / Jaune | Jeu Garçon | Oui, triviallement. |
| 2 | Or / Argent / Cristal | Couleur du jeu pour garçon | Oui, triviallement. |
| 3 | Rubis / Saphir / Emeraude / Rouge-feu / Vert-feuille | Le jeu avance | Oui, triviallement. |
| 4 | Diamant / Perle / Platine / Or Cœur / SoulSilver | Nintendo DS | Oui, il a besoin d'un appareil décent |
| 5 | Noir / Blanc / Noir 2 / Blanc 2 | Nintendo DS | Oui, il a besoin d'un appareil décent |
| 6 vers l'avant | X/Y, ORAS, Soleil/Lune, Épée/Shield, BDSP, Écarlate/Violet | 3DS / Commutateur | Aucune option viable |

Dans la pratique, le jeu téléphonique couvre les générations 1 à 5, qui comprend commodément les entrées les plus mémorisées. La génération 6 et plus tard n'a pas de chemin d'émulation pratique sur les téléphones: le projet original Citra fermé pour des raisons légales, et ses fourchettes sont de peu d'utilisation sur le matériel mobile.

## 2. Historique

### 2.1 Emulateurs autonomes par rapport aux carottes

- **Les émulateurs autonomes** couvrent un système chacun (par exemple, Mon garçon! ne fait que l'ACS).
- **Frontend + architecture de base**, lancé par RetroArch, divise le shell de l'application du code d'émulation. Cores (standard libre) plug in par système: mGBA pour GBA, MelonDS pour NDS, etc.

### 2.2 ROM, sauvegardes et BIOS

- **ROM**: images de jeux par plate-forme — `.gb` / `.gbc` pour GB/GBC, `.gba` pour GBA, `.nds` pour NDS (de nombreux émulateurs lisent directement les archives).
- **En-jeu enregistre**: écrit par le jeu lui-même, fichiers binaires simples. GB utilise 8Ko / 32Ko (Or/Argent avec RTC utiliser la variante 32Ko), GBA généralement 64Ko / 128Ko (Emerald utilise 128Ko flash), NDS varie par jeu. Les émulateurs autonomes les stockent comme `.sav` ; RetroArch utilise `.srm` . Les deux échangeurs dans la plupart des cas (un renom suffit); les erreurs de taille ont besoin d'outils de conversion.
- **État d'enregistrement**: instantanés complets de machine (SRAM + CPU + VRAM) pris à tout moment. Ils appartiennent à un noyau d'émulateur et ne sont pas portables à travers les cœurs.
- **BIOS**: L'émulation GB/GBC/GBA envoie généralement un remplacement open source ou fonctionne sans un. Certains cœurs NDS nécessitent un BIOS officiel (le vider de votre propre console).

### 2.3 Caractéristiques communes

- **Fast-forward**: vitesse 2×–16× pour sauter le dialogue, l'éclosion d'oeufs et le broyage.
- **Les codes de la chaleur**: GameShark, Action Replay et CodeBreaker formats, tous largement pris en charge. Les codes sont liés à la révision exacte du jeu — japonais, américains, et les versions corrigées/translationnelles ont besoin de leurs propres codes.
- **Shaders / filters**: échelle entière pour pixels crispés; grille LCD et les shaders CRT recréent des looks d'écran d'époque.
- **Mappage d'entrée**: mise en page, taille et opacité des boutons virtuels sont personnalisables; les contrôleurs physiques map to any button.

## 3. Emulateurs Android

Android a l'écosystème émulateur le plus profond.

### 3.1 Go/GBC

| Émulateur | Type | Annexe |
|---|---|---|
| Pizza Boy GBC | Standalone | Meilleure compatibilité et options de filtre; la version gratuite est complète, payant ajoute des filtres haute précision |
| Lémuroïde | Frontière | base libretro, couvre GB/GBC/GBA/NDS, libre et sans publicité avec aucun réglage |
| Rétro-Archives | Frontière | Les carottes Gambatte et SameBoy sont les plus précises; de nombreux réglages, convient aux bricoleurs |
| GBC.emu / Mon vieux garçon! | Standalone | Options payées de longue date, pas d'annonces |

### 3.2 L'ACS

| Émulateur | Type | Annexe |
|---|---|---|
| Mon garçon ! | Standalone | L'émulateur GBA le plus utilisé; gratuit avec des annonces, payé supprime les annonces et déverrouille tout |
| Pizza Boy GBA | Standalone | App Soeur à Pizza Boy GBC, riches options vidéo |
| GBA.emu | Standalone | Ancienne option fiable payée |
| Lémuroïde | Frontière | Même que 3.1 |
| Rétro-Archives | Frontière | Noyaux: mGBA (précision), gpSP (vitesse), VBA-M |

### 3.3 NDS

| Émulateur | Type | Annexe |
|---|---|---|
| DraStic | Standalone | La norme de facto pour NDS sur les téléphones; application bon marché payée, des années de mises à jour régulières, forte optimisation de taux de cadre |
| Lémuroïde | Frontière | Bundles DeSmuME / MelonDS coeurs; le choix de la route libre, mais exigeant sur la SoC |
| Rétro-Archives | Frontière | Le noyau MelonDS supporte l'émulation Wi-Fi, bien que la configuration sur les téléphones soit en jeu |

Le NDS a deux écrans, tenant un téléphone dans les cartes de portrait naturellement à "écran supérieur + écran inférieur tactile", ce qui convient à l'écran inférieur piloté par le menu de Pokémon. Modes de paysage mapper l'écran tactile aux boutons ou une zone tactile flottante.

### 3.4 Frontends et gestion de la bibliothèque

Pour les collections plus grandes, les frontends organisent des bibliothèques ROM avec des couvertures d'art :

- **Daijishō**: interface polie, grattage automatique des métadonnées.
- **Pegasus**: open source, thème flexible.
- **DIG**: frontend vétéran avec auto-scan répertoire.
- **Lemuloïde**: est livré avec sa propre vue de bibliothèque; la faible valeur par défaut.

### 3.5 Forces et faiblesses

Points forts : totalement hors ligne ; meilleure compatibilité et fonction set ; sauvegardes sont des fichiers simples qui voyagent n'importe où ; bon support de contrôleur.

Faiblesses : vous fournissez vos propres ROM ; plusieurs générations signifient une ou deux applications ; les versions gratuites transportent des annonces ou des achats dans l'application.

## 4. Émulateurs iOS

L'émulation iOS a connu trois phases : l'ère du certificat d'entreprise précoce (applications révoquées au hasard), la relaxation politique post-2024 qui a amené des émulateurs à l'App Store, et le chargement latéral de l'UE. Aujourd'hui, la version du magasin est primaire et le chargement latéral du repli; la disponibilité varie selon la région, donc vérifiez votre front de magasin local.

### 4.1 Options de stockage

| Émulateur | Annexe |
|---|---|
| Delta | La norme iOS, descendue de GBA4iOS. Une application couvre GB / GBC / GBA / NDS, avec support de contrôleur, des états d'économie multi-slots, des peaux et des avant rapides |
| Rétro-Archives | Le client officiel de libretro; même ligne de base que le bureau |
| Autres applications autonomes | Apparition dans les vitrines régionales; vérification des cotes |

### 4.2 Rechargement latéral (pour les régions sans accès au magasin)

Sideloading installe des applications en dehors de l'App Store. Trois itinéraires communs:

- **AltStore / SideStore**: base de signature-développeur; les certificats durent 7 jours, avec résignation automatique (SideStore resigns on-device).
- **Signature de codeX** : signez avec votre propre identifiant Apple via un Mac ; la méthode la plus complète.
- ** Signatures permanentes de style TrollStore** : s'appuyer sur des exploits dans des versions OS spécifiques, appliquer de manière étroite et sont hors de portée ici.

La première configuration prend un ordinateur et environ une demi-heure; l'utilisation quotidienne n'est pas affectée.

### 4.3 Forces et faiblesses

Points forts : Delta seul couvre chaque système cible ; les contrôleurs s'apparient instantanément ; les constructions de magasin n'ont pas besoin de maintenance de signature.

Faiblesses: la disponibilité en magasin fluctue avec la politique; les appareils pré-A13 fonctionnent mal NDS; l'importation de ROM passe par la feuille de partage de l'application Fichiers et est plus clongue que Android; certificats surchargés ont besoin d'entretien.

## 5. Jeu basé sur le navigateur

Techniquement, les cœurs d'émulateurs compilés par WebAssembly (principalement EmulatorJS, qui enveloppe les cœurs de libretro) fonctionnent localement dans le navigateur pendant que les fichiers de jeu se streament; sauvent restent locaux ou dans le cloud.

Parmi les sites de ce genre, la bibliothèque et l'expérience la plus complète est [PlayRetroHub](https://playretrohub.com) :

- Des dizaines de milliers de jeux intégrés; Pokémon Generations 1–5 sont essentiellement complets, en plusieurs langues, avec des ROM chinois prêts à partir
- Aucun téléchargement ou installation; fonctionne sur iOS, Android, PC et tablettes dans les navigateurs principaux
- Web save states plus in-game sauve, Cloud synchronise sous un compte, et enregistre l'exportation
- Commandes tactiles, contrôleurs Bluetooth, claviers, plus les modes à deux joueurs à même écran et à deux places chaudes
- Les pages de jeu contiennent des descriptions, des informations de sortie et des articles de couverture pour la navigation

### Forces et faiblesses

Points forts : aucune configuration et zéro configuration ; utilisation minimale de stockage ; poursuite sans soudure des dispositifs croisés ; un lien est tout ce qu'il faut pour partager avec un ami.

Faiblesses : nécessite une connexion réseau persistante ; dépend du fonctionnement continu du site, donc l'exportation enregistre régulièrement ; personnalisation peu profonde (trêves personnalisées et patchs spéciaux) par rapport à l'émulation locale ; latence audio légèrement plus élevée que les émulateurs natifs (imperceptible dans les RPG à tour de rôle).

## 6. Diffusion à partir d'un PC

Le téléphone agit comme affichage et entrée pendant qu'un PC fait le travail. Convient aux utilisateurs qui ont déjà une configuration d'émulation de PC.

- **LAN streaming**: Sunshine (serveur open source, côté PC) + Moonlight (client open source, côté téléphone). Sur un réseau local, la latence reste environ 10 ms avec 1080p 60 fps à un coût de réseau modeste.
- **Retrait en continu**: les réseaux de superposition (ZeroTier, Tailscale, et similaire) mettent les deux appareils sur un réseau virtuel, puis Moonlight se connecte dessus. La qualité dépend des liaisons ascendantes des deux extrémités; réduire le débit et la résolution au besoin.

Le streaming couvre également toute la bibliothèque de jeux PC, Pokémon de côté. L'émulation NDS côté PC est la plus capable (réalisation haute résolution, shaders, émulation Wi-Fi MelonDS), et le streaming apporte tout au téléphone.

Faiblesses : le PC doit rester en ligne et sur Internet ; la qualité à distance dépend du réseau ; la plus grande configuration des quatre itinéraires.

## 7. Contrôleurs et accessoires

- **Contrôles télescopiques**: les pinces de téléphone au milieu, s'approchant d'un facteur de forme portatif. La meilleure sensation pour les RPG; options capables commencent autour des prix d'entrée de gamme.
- ** Contrôleurs Bluetooth**: Pads Xbox / PlayStation / Switch Pro avec Android et iOS, reconnus automatiquement par les émulateurs.
- ** Optimisation des outils** : chaque émulateur général prend en charge la mise en page personnalisée, la taille et l'opacité des boutons virtuels.

## 8. Questions spécifiques à Pokémon

### 8.1 Enregistrer la migration et la sauvegarde

- Les sauvegardes dans le jeu ( `.sav` / `.srm` ) sont des fichiers standard : copiez-les entre les émulateurs, exportez-les à partir de sites basés sur le navigateur et sauvegardez-les régulièrement dans le stockage dans le cloud.
- `.sav` ↓ `.srm` : généralement le même fichier avec une extension différente; les erreurs de taille (par exemple GBA 64Ko vs 128Ko) appellent pour les outils de conversion.
- Avancé : le matériel existe pour écrire `.sav` dans des cartouches authentiques (qui nécessite un dispositif clignotant et un panier compatible), permettant d'économiser l'échange entre l'émulation et le matériel réel.
- Transfert transgénérationnel : Gen 3 → Gen 4 linking (Pal Park) fonctionne dans des configurations à double émulation en utilisant la fonction de fente GBA de NDS (MelonDS prend en charge cette).

### 8.2 Horloge en temps réel

Or / Argent / Cristal et Emerald ont des événements horloge (croissance des baies, marées, frères et sœurs du jour de la semaine). Les émulateurs ont besoin de RTC (réalité-horloge) activés avec des données horloge dans l'épargne. Les émulateurs de flux principal supportent cela; les ROM patchés (par exemple vieux ROM hacks avec des patchs horloge enlevé) peuvent se comporter différemment.

### 8.3 Négociation et lutte

Le lien le plus faible de l'émulation, par plate-forme:

- **GB / GBC**: peu de besoins (seulement quelques évolutions commerciales de Gen 1); pas de solution téléphonique pratique, bien que l'émulateur BGB relie sur LAN sur PC.
- **GBA**: My Boy! prend en charge le jeu de liens Bluetooth / Wi-Fi et peut terminer les évolutions commerciales; l'application de bureau mGBA est également connectée. La stabilité varie selon les réseaux des deux côtés.
- ** NDS**: MelonDS propose une émulation Wi-Fi sur le bureau, avec configuration de téléphone impliquée. Le trading Gen 4/5 s'appuie sur les services en ligne maintenant fermés de Nintendo; l'émulation sans fil locale reste difficile.
- **Sites basés sur le navigateur**: certains offrent des salles multijoueurs brodées par serveur, plus simples que l'émulation locale et dépendant de l'implémentation du site.
- **Conseil pratique**: si le trading et le battage sont le point, une console utilisée plus un panier flash est la réponse la plus complète. Les lancers monojoueur peuvent ignorer entièrement cette section.

### 8.4 Événement Pokémon et distributions

L'ancienne Pokémon mythique (Mew, l'événement cristal Lugia, Jirachi, et similaire) dépendait de distributions physiques ou périphériques spéciaux (le e-Reader et les amis). L'émulation peut les recréer via la distribution des patchs ROM et enregistrer l'injection. Le support varie par émulateur ; la chaîne d'outils de bureau est la plus mature, avec le téléphone jouant n'importe quel sauvegarde sort.

### 8.5 Traductions et ROM hacks

- ** Chinois officiel** : Pokémon a obtenu le chinois officiel seulement de la génération 7 (Sun/Moon). Les générations 1 à 5 existent comme des traductions de ventilateur. Les ROM chinois sont préchargés sur le site de navigateur mentionné ci-dessus; l'utilisation locale nécessite de les sourciller vous-même.
- **Les hacks remarquables**: les poids lourds chinois comprennent -Radical Red, Unbound, et Glazed. Presque tous sont construits sur FireRed / LeafGreen / Emerald et fonctionnent directement dans les émulateurs GBA.
- **Patching**: hacks navire comme IPS / UPS patchs appliqués à un ROM propre avec un outil comme Flips. Hack sauvegardes sont indépendants des sauvegardes du jeu de base, et les codes de triche doivent provenir de la propre liste de codes du hack.

### 8.6 Formats et versions de chauffage

- Formats: GameShark (GS), Action Replay (AR), CodeBreaker (CB); les émulateurs traditionnels acceptent les trois.
- Reliure de version: les codes correspondent à la révision de la région du jeu. Utilisez les codes correspondant à la version sur laquelle votre traduction est basée; les codes erronés ne font rien ou les sauvegardes corrompues.
- Habit : sauvegardez l'enregistrement avant d'activer les codes ; les codes d'espèces suivent l'index interne de chaque jeu.

## 9. Comparaison et recommandations

| Dimension | Android local | iOS local | Navigateur | Diffusion sur PC |
|---|---|---|---|---|
| effort de mise en place | Installer 1–2 applications | Installer 1 application (ou chargement latéral) | Aucune | Plus haut; configuration côté PC |
| Réseau nécessaire | Numéro | Numéro | En continu | Réseau LAN ou réseau de superposition |
| Utilisation hors ligne | Oui | Oui | Numéro | Oui sur LAN |
| Enregistrer la portabilité | Complète | Complète | Exportation, dépendant du site | Suivre l'émulateur PC |
| Plafond de la caractéristique | Haut (chèvres, ombrers, lien) | Haut (Delta fait tout) | Moyenne (couverture des bases) | Plus haut (puissance PC complète) |
| Exigences de performance | Moyenne | Moyenne (les NDS favorisent les puces plus récentes) | Faible | Faible (PC fait le travail) |
| Meilleur pour | Les joueurs Android dans pour le long terme | Utilisateurs d'iPhone | Réjouis occasionnels, appareils empruntés, commutation multi-appareils | Configurations PC existantes |

## 10. FAQ

** L'émulation est-elle légale?**
Les imitateurs sont légaux. Les fichiers ROM et BIOS sont protégés par copyright; utilisez uniquement les fichiers qui sont déposés à partir de copies que vous possédez.

**Comment est NDS Pokémon sur un téléphone?**
L'orientation portrait recrée la mise en page double écran et l'écran inférieur tactile se sent natif; HeartGold/SoulSilver sont les entrées de Gen 4 standout sur mobile. Gen 5 se penche moins sur l'écran tactile et fonctionne bien. Les puces de drapeau maintiennent les taux d'images complets tout au long; les puces de milieu de gamme favorisent les réglages DraStic ou inférieur.

**Peut-on enregistrer la synchronisation entre Android, iPhone et PC?**
Oui. Les sauvegardes dans le jeu sont des fichiers standard lisibles par n'importe quel émulateur. Pointez le répertoire de sauvegarde de chaque périphérique dans un dossier couplé au cloud, et évitez d'exécuter deux périphériques en même temps.

**Le jeu de navigateur contre l'émulation locale : qui semble mieux ?**
L'émulation locale mène légèrement, principalement en latence audio et en liberté de shader. Les noyaux WebAssembly sont précis pixel; les RPGs basés sur le tour ne montrent aucune différence perceptible dans l'image.

**Les contrôles de tous les types se sentent mal — maintenant quoi?**
Les RPGs à base de tour ne nécessitent presque rien des contrôles, et les boutons virtuels coûtent peu à apprendre. Si cela vous dérange encore, un contrôleur télescopique d'entrée de gamme supprime entièrement le problème.

## 11. Notes juridiques

- Le logiciel d'émulateur est légal; cet article ne fait référence à aucune source de ROM.
- Jetez vos jeux à partir de copies que vous possédez légalement.
- Les correctifs Hack sont généralement distribuables (actifs originaux seulement) et ne contiennent que les données de modification — les appliquer à votre propre ROM propre.
- Acheter des versions payantes d'émulateur par les canaux officiels pour soutenir le développement.

---

Cet article est maintenu au fil du temps. Les questions et les relations publiques avec de nouvelles options, des développements d'émulateurs ou des corrections sont les bienvenus.
