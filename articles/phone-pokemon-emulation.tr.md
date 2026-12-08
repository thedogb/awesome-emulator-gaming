# Telefon Mix Pokémon: Onun Yaklaşımı Bir Karşılaştırması

**Diller**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Türkçe** | [More languages](../README.md#languages)

Pokémon oyunları çalıştırma için mevcut seçeneklerin toplanması ve karşılaştırması (Generations 1–5) bir telefonda → emülatör listeleri → Pokémon özel konular → karar kılavuzu oynamak için dört yol.

** Dils**: [中文](phone-pokemon-emulation.md) | ** İngilizce** | [日本語](phone-pokemon-emulation.ja.md) | [More languages](../README.md#languages)

## İçerikler

- [1. Kapsam: Hangi oyunlar bir telefonda çalışır](#1-kapsam-hangi-oyunlar-bir-telefonda-çalışır)
- [2. Arka plan](#2-arka-plan)
- [3. Android emülatörleri](#3-android-emülatörleri)
- [4. iOS emülatörleri](#4-ios-emülatörleri)
- [5. Browser tabanlı oyun](#5-browser-tabanlı-oyun)
- [6. Bir PC'den bir PC](#6-bir-pc-den-bir-pc)
- [7. kontrolörler ve aksesuarlar](#7-kontrolörler-ve-aksesuarlar)
- [8. Pokémon-spesifik konular](#8-pokémon-spesifik-konular)
- [9. Karşılaştırma ve öneriler](#9-karşılaştırma-ve-öneriler)
- [10. SSS](#10-sss)
- [11. Yasal notlar 11.](#11-yasal-notlar-11-)

## 1. Kapsam: Hangi oyunlar bir telefonda çalışır

| Nesil Nesil | Main serisi | Orijinal platform | Bir telefonda yanlış mı? |
|---|---|---|---|
| 1 1 1 1 1 | Red / Green / Blue / Sarı / | Game Boy | Evet, önemsiz |
| 2 2 2 2 | Altın / Gümüş / Kristal | Game Boy Color Color | Evet, önemsiz |
| 3 3 3 | Ruby / Sapphire / Emerald / FireRed / LeafGreen | Game Boy Advance | Evet, önemsiz |
| 4 4 4 4 4 4 | Elmas / Pearl / Platinum / HeartGold / SoulSilver / Platinum / HeartGold / SoulSilver | Nintendo DS | Evet, iyi bir cihaza ihtiyaç duyar |
| 5 5 5 5 | Black / White / Black 2 / White 2 | Nintendo DS | Evet, iyi bir cihaza ihtiyaç duyar |
| 6 onward | X/Y, ORAS, Sun/Moon, Kılıç /Shield, BDSP, Scarlet/Violet | 3DS / Anahtar | Uygun bir seçenek yok |

Pratikte, telefon oyun Nesilleri 1 ile 5 arasında kapsar, bu uygun şekilde en düşkün girişleri içerir. Nesil 6 ve daha sonra telefonlarda pratik bir emülasyon yolu yoktur: orijinal Citra projesi yasal nedenlerle kapatılır ve çatalları mobil donanımda küçük kullanımlıdır.

## 2. Arka plan

### 2.1 Standalone emülatörs vs. temelleri

- **Standalone emülatörleri ** her bir sistemi kaplar (örneğin My Boy! sadece GBA yapar).
- **Frontend + temel mimarlık**, RetroArch tarafından öncül, emulation kodundan alınan uygulama kabuğunu bölünür. Cores (libretro standard) sisteme yapıştırın: mGBA for GBA, MelonDS for NDS, and so on.

### 2.2 ROM'lar, tasarruflar ve BIOS

- **ROMs **: platform tarafından oyun görüntüleri – `.gb` / `.gbc` for GB/GBC, `.gba` for GBA, `.nds` for NDS (many emulators doğrudan arşivleri okunur).
- **Oyunda tasarruflar**: oyun kendisi tarafından yazılmış, düz ikili dosyaları. GB 8KB / 32KB ( RTC ile Altın / Altın) 32KB değişkeni kullanır, GBA yaygın olarak 64KB / 128KB (Emerald 128KB flaş kullanır), NDS oyun başına değişir. Standalone emülatörleri onları `.sav`; RetroArch `.srm` kullanır . Çoğu durumda iki değişim kullanır (en azından 64KB olarak adlandırılır); yanlış boyuta ihtiyaç duyar.
- **Kaynaklar**: tam makine anlıkları (SRAM + CPU + VRAM) herhangi bir anda alınan.Bir tane bir emülatör çekirdeğine ait ve temelleri arasında taşınabilir değildir.
- **BIOS**: GB/GBC/GBA emulation genellikle açık kaynak yedek veya tek bir NDS çekirdeği olmadan çalışır.

### 2.3 Ortak özellikler

- **Fast-readping diyalogu, yumurta tarama ve taşlama için 2×-16 × hız.
- **Cair kodları**: GameShark, Action Replay ve CodeBreaker formatları, tüm yaygın olarak desteklenen kodlar tam oyun revizyonuna bağlıdır - Japonca, ABD ve yamalı / her birinin kendi kodlarına ihtiyacı vardır.
- **Shaders / filtreler **: crisp piksel için tam ölçeklendirme; LCD ağ ve CRT gölgeleyicileri yeniden ortaya çıkıyor.
- **Input mapping**: sanal düğme düzeni, büyüklüğü ve opaklık özelleştirilebilir; fiziksel kontrolörler herhangi bir düğmeye harita.

## 3. Android emülatörleri

Android en derin emülatör ekosistemine sahiptir. Platformda Ortak seçimler:

### 3.1 GB / GBC

| Emulator | Tipi Tipi Tipi Tipi Tipi Tipi | Notlar Notlar Notlar Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not |
|---|---|---|
| Pizza Boy GBC | Standalone | En iyi uyumluluk ve filtre seçenekleri; ücretsiz sürüm tamamlandı, ücretli yüksek çözünürlük filtreleri ekliyor |
| Lemuroid | Frontend | libretro-based, GB/GBC/GBA/NDS, ücretsiz ve sıfır kurulum ile ücretsiz olarak kapsar |
| RetroArch | Frontend | Gambatte ve SameBoy çekirdeği en doğru; birçok ayar, pekerers |
| GBC.emu / My Old Man! | Standalone | Uzun zamandır ücretli seçenekler, reklam yok |

### 3.2 GBA

| Emulator | Tipi Tipi Tipi Tipi Tipi Tipi | Notlar Notlar Notlar Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not |
|---|---|---|
| Oğlum! | Standalone | En yaygın kullanılan GBA emülatörü; reklamlarla ücretsiz olarak, reklamlar reklamlarını kaldırır ve her şeyi açar |
| Pizza Boy GBA | Standalone | Pizza Boy GBC'ye kız kardeş uygulaması, zengin video seçenekleri |
| GBA.emu | Standalone | Eski güvenilir ücretli seçenek seçeneği |
| Lemuroid | Frontend | Aynısı 3.1 olarak |
| RetroArch | Frontend | Cores: mGBA (accuracy), gpSP (hızlı), VBA-M |

### 3.3 NDS

| Emulator | Tipi Tipi Tipi Tipi Tipi Tipi | Notlar Notlar Notlar Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not |
|---|---|---|
| DraStic | Standalone | NDS için gerçeko standardı; ucuz ücretli uygulama, sürekli güncellemeler, güçlü çerçeveli optimizasyon yılları |
| Lemuroid | Frontend | Sches DeSmuME / MelonDS çekirdeği; ücretsiz-route seçimi, ancak SoC'de talep edilen |
| RetroArch | Frontend | MelonDS çekirdeği Wi-Fi emulation'ı destekler, ancak telefonlarda kurulum dahil edilir |

NDS'nin iki ekran vardır; portre haritalarında bir telefon tutmak doğal olarak "top ekran + touch alt ekran", hangi Pokémon'un menüye dayalı daha düşük ekran.

### 3.4 Frontends ve kütüphane yönetimi

Daha büyük koleksiyonlar için, ön uçlar ROM kütüphanelerini kapak sanatla organize eder:

- **Daijishō**: Pared arayüz, otomatik metadata kazı.
- **Pegasus **: açık kaynak, onları esnek.
- **DIG**: Şeftali oto-scan ile gaz öngeç.
- **Lemuroid**: Kendi kütüphane görüşleriyle gemiler; düşük maliyetli varsayılan.

### 3.5 Kuvvetler ve zayıflıklar

Güçlüler: tamamen çevrimdışı; en iyi uyumluluk ve özellik seti; tasarruflar her yerde seyahat eden düz dosyalardır; iyi kontrol desteği.

Zayıflıklar: Kendi ROMlarınızı tedarik edersiniz; birden çok nesil bir veya iki uygulama anlamına gelir; ücretsiz versiyonlar reklamlar veya uygulama satın alma yapar.

## 4. iOS emülatörleri

iOS emulation üç aşamadan geçti: erken işletme-certificate dönemi (normalde geri çekildi), App Store'a gelen post-2024 politika rahatlaması ve AB yan yükü. Bugün mağaza versiyonu birincil ve yan yükleniyor; bölge tarafından erişilebilirlik değişir, bu yüzden yerel mağazanızı kontrol edin.

### 4.1 Mağaza seçenekleri

| Emulator | Notlar Notlar Notlar Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not Not |
|---|---|
| Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta Delta | iOS standardı, GBA4iOS'tan indi. One app, GB / GBC / GBA / NDS'yi kontrol desteğiyle, multi-slot tasarruf devletleri, derileri ve hızlı ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri ileri |
| RetroArch | Resmi kütüphaneci; masaüstü olarak aynı temel çizgi |
| Diğer standalone uygulamaları | Bölgesel mağaza cephelerinde görünür; çek derecelendirmeleri kontrol edin |

### 4.2 Sideloading ( Mağaza girişi olmadan bölgeler için)

App Store dışındaki yükleme uygulamaları. Üç ortak rota:

- **Alt Shop / Side Mağaza**: geliştirici-signature tabanlı; 7 gün önce sertifikalar otomatik olarak yeniden imzalanır (Side Shop yeniden imzalanır).
- **Xcode imzası**: kendi Apple ID ile bir Mac aracılığıyla imza; en çok kitap yöntemi.
- **Troll Mağaza tarzı kalıcı imzalar **: Belirli OS versiyonlarında sömürülere güvenmek, dar bir şekilde uygulayın ve burada kapsamın dışındadır.

İlk kez kurulum bir bilgisayar ve yaklaşık yarım saat sürer; günlük kullanım etkilenmez.

### 4.3 Kuvvetler ve zayıflıklar

Güçlüler: Delta tek başına her hedef sistemi kapsar; kontrolörler çift anında; mağaza inşaları imza bakımına ihtiyaç duymaz.

Weaknesses: Politika ile açıklanabilirlik; öncesi cihazlar NDS'yi kötü bir şekilde çalıştırır; ROM ithalat, Files app's share page and is clunkier than Android; sideloaded sertifikalar bakımına ihtiyaç duyar.

## 5. Browser tabanlı oyun

Yüklemek için hiçbir şey: bir sayfa açın ve oynayın. Teknik olarak, WebAssembly-compiled emülatör çekirdeği (çoğuly EmulatorJS, which cans libretro cores) yerel olarak tarayıcıda, oyun dosyaları yayınlarken, yerel olarak kalır; yerel veya bulutta kalır.

Bu tür siteler arasında, en tam kütüphane ve deneyim [PlayRetroHub](https://playretrohub.com):

- On binlerce yerleşik oyun; Pokémon Nesils 1-5 aslında çok sayıda dilde, Çin ROM'ları ile birlikte, Çin ROM'ları inşa etmeye hazır
- İndirme veya yükleme; iOS, Android, PC ve tabletlerde ana tarayıcılarda çalışır
- Web, eyaletleri artı oyun tasarruf eder, bulut senkronizasyonu bir hesap altında kurtarır ve ihracat tasarruf eder
- Touch kontrolleri, Bluetooth kontrolörleri, klavyeler, artı aynı ekran ve sıcak-seat iki oyuncu modları
- Oyun sayfaları açıklamalar, salıverme bilgileri ve tarama sanatı ile ilgili olarak kapaklar

### Güçler ve zayıflıklar

Kuvvetler: sıfır yükleme ve sıfır yapılandırma; minimum depolama kullanımı; sorunsuz çapraz takip; bir bağlantı bir arkadaşla paylaşmak için gereken her şeydir.

Zayıflıklar: kalıcı bir ağ bağlantısı gerektirir; site devam eden operasyona bağlıdır, bu yüzden ihracat düzenli olarak kurtarır; yerel emulation ile kıyasla sığ özelleştirme (kırıklama ve özel yamalar); yerel emülatörlerden biraz daha yüksek ses gecikmeli (belirli RPG'lerde algılanabilir).

## 6. Bir PC'den bir PC

Telefon, bir PC işi yaparken ekran ve giriş olarak hareket eder. zaten bir PC emulation kurulumuna sahip olan kullanıcılar.

- **LAN akış**: Sunshine (open-source server, PC side) + Moonlight (open-source client, telefon tarafında). Yerel bir ağda, latency, mütevazı ağ maliyetinde 1080p 60 fps ile 10 ms civarında kalır.
- **Remote streaming**: Overlay ağ (ZeroTier, Tailscale ve benzer) her iki cihazda bir sanal LAN'a da bağlanır, sonra Moonlight her iki uçlu bağlantıya bağlıdır; her iki uçlu ve gerekli olan karara bağlıdır.

Ayrıca tüm PC oyun kütüphanesini, Pokémon'u bir kenara bırakır. PC-side NDS emulation en yetenekli (yüksek çözünürlüklü, gölgeler, MelonDS Wi-Fi emulation), ve hepsini telefona getirir.

Weaknesses: PC'nin ve online olması gerekir; uzaktan kalite ağa bağlıdır; dört rotanın en kurulumu.

## 7. kontrolörler ve aksesuarlar

- **Teleoskopik kontrolörler **: ortadaki telefon çatlakları, bir el formu faktörüne yaklaştı. RPG için en iyi his; yetenekli seçenekler giriş seviyesindeki fiyatlar etrafında başlar.
- **Mavitooth kontrolörleri **: Xbox / PlayStation / Switch Pro peds çift hem Android hem de iOS ile otomatik olarak sürümler tarafından tanınan.
- ** Ekran optimizasyonu**: Her ana akım emülatörü, özel düzeni, boyutunu ve sanal düğmeler için opaklığı destekler. Portre bir-la oyun elbise turn-based Pokémon doğal olarak.

## 8. Pokémon-spesifik konular

### 8.1 Göç ve yedekleme

- Oyun tasarrufu (`.sav` / `.srm`) standart dosyalardır: emülatörler arasında kopyalayın, tarayıcı tabanlı sitelerden ihraç edin ve onları düzenli olarak bulut depolamaya geri dönün.
- `.sav` . `.srm`: genellikle farklı bir uzatma ile aynı dosya; boyut yanlış eşleştirmeler (örneğin GBA 64KB vs 128KB) dönüşüm araçları için çağrı.
- Gelişmiş: Donanım `.sav`'i gerçek kartuşlara geri yazmak için var (tek bir flaş cihazı ve uyumlu bir araba), emulation ve gerçek donanım arasında değişim sağlar.
- Cross-jenerasyon transfer: Gen 3 → Gen 4 bağlantı (Pal Park) NDS'nin GBA slot özelliği kullanılarak ikili-emulation kurulumlarında çalışır (MelonDS bunu destekler).

### 8.2 Gerçek zamanlı saat

Altın / Gümüş / Kristal ve Emerald saat etkinliklerine sahiptir (köpek büyüme, gelgitler, günlük kardeşleri) RTC'ye (Real-Time Saat) izin verir, bu verileri tasarruf eden ana akım emülatörleri destekler; yamalı ROM'lar (örneğin, eski ROM’lar, saat yamalar ile hackler) farklı davranabilir.

### 8.3 Ticaret ve Mücadele

Emulation'ın en zayıf halkası, platform başına:

- **GB / GBC**: az ihtiyaç (yalnızca bir avuç Gen 1 ticaret evrimi); pratik telefon çözümü değil, BGB’nin PC'de LAN üzerindeki emülatör bağlantıları.
- **GBA**: My Boy! Bluetooth / Wi-Fi bağlantı oyunu destekler ve ticaret evrimlerini bitirebilir; mGBA masaüstü uygulaması da bağlantıları. Stability her iki taraf ağla değişir.
- **NDS **: MelonDS, masaüstünde Wi-Fi emulation sunar, dahil telefon kurulumu ile. Gen 4/5 ticaret Nintendo'nun şu anda kapalı online hizmetlere eğildi; yerel kablosuz emulation zor kalır.
- **Browser tabanlı siteler **: Bazı sunucuya binmiş multiplayer odalar, yerel emulation'tan daha basit ve sitenin uygulanmasına bağlı.
- **Practical tavsiyesi**: Ticaret ve mücadele noktası ise, kullanılan bir konsol artı bir flash kart en tam cevap. Single-player bu bölümü tamamen görmezden gelebilir.

### 8.4 Event Pokémon ve dağıtım

Yaşlı mitical Pokémon (Mew, Lugia kristal olayı, Jirachi ve benzer) fiziksel dağıtımlara veya özel periferilere bağlı olarak ( e-Reader ve arkadaşlar) Emulation onları dağıtım ROM yamaları aracılığıyla yeniden oluşturabilir ve enjeksiyon yoluyla tasarruf eder; masaüstü aracıchain, her ne olursa olsun tasarruf eden en olgundur.

### 8.5 Çeviri ve ROM hackler

- **Resmi Çin**: Pokémon sadece Nesil 7 (Sun/Moon) Nesiller 1-5'ten gelen resmi Çince'ye sahip oldu.Çin ROM'lar yukarıdaki tarayıcı sitesinde önceden yükleniyor; yerel kullanım onları kendiniz tedarik etmek gerektirir.
- **Mükemmel hackler **: Çin-komünite standoutlar . (Ultimate Emerald) ve . (Pitch Black); İngilizce ağır ağırlıklar Radikal Red, sınırsız ve camlı. neredeyse hepsi FireRed / Green / Emerald'de inşa edilmiştir ve doğrudan GBA emülatörlerinde çalıştırılır.
- **Patching**: IPS / UPS yamaları Flips gibi bir araçla temiz bir ROM'a uygulanan hackler gemiyi vuruyor. Hack kurtarmalar, temel oyunun kurtarmalarından bağımsızdır ve hack kodlarından gelmelidir.

### 8.6 Hile formatları ve versiyonları

- Biçimler: OyunShark (GS), Action Replay (AR), CodeBreaker (CB); ana emülatörler üçünü kabul eder.
- Versiyon bağlayıcı: kodları oyunun bölge revizyonunu eşleştirin. Çevirinizin hangi sürüme dayandığı kodları kullanın; yanlış kodlar hiçbir şey yapmaz veya yozlaştırır.
- Habit: kodların izin vermeden önce tasarruf edin; türler kodları her oyunun içsel indeks siparişini takip eder.

## 9. Karşılaştırma ve öneriler

| Boyut Boyut | Android yerel | iOS yerel | Tarayıcı Tarayıcı Tarayıcı | PC streaming |
|---|---|---|---|---|
| Yeniden yükleme çabalayın | 1-2 uygulama yükleme | 1 uygulama (veya yan yük) | Hiçbir şey yok | En yüksek; PC-side  configure |
| Ağ gerekli | Hayır hayır hayır hayır hayır | Hayır hayır hayır hayır hayır | Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli Sürekli | LAN veya overlay ağ |
| Offline kullanımı | Evet Evet Evet Evet | Evet Evet Evet Evet | Hayır hayır hayır hayır hayır | Evet LAN |
| Kurtarılabilirlik | Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full | Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full Full | İhracatlanabilir, site-bağlantı | PC emülatörünü Takip Ediyor |
| Özel tavan | Yüksek (keats, gölgeler, bağlantı) | Yüksek (Delta hepsini yapar) | Orta (basitler kapıldı) | En yüksek (tüm PC gücü) |
| Performans talepleri talep ediyor | Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta Orta | Medium (NDS yeni çipleri destekliyor) | Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low Low | Low (PC iş yapar) |
| En İyi For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best For Best for Best for Best For Best for Best for Best for Best for Best for Best for Best for Best for Best for Best for Best for Best for Best for | Android oyuncuları uzun haul | iPhone kullanıcıları | Günlük replay, ödünç cihazlar, multi-device geçiş | Mevcut PC kurulumları |

## 10. SSS

** Yasal mı?**
Emulators yasal. ROM'lar ve BIOS dosyaları telif hakları altındadır; kendi kopyalardan sadece dosyaların boşaltılması.

** Bir telefonda NDS Pokémon nasıl?**
Portre yönelimi, çift ekranlı düzeni yeniden yaratır ve dokunuş odaklı daha düşük ekran yerli hissediyor; Kalp Altın / SoulSilver mobil cihazlarda dört kat daha fazla Gen girişleri yapıyor. Gen 5 dokunaklı ekranda ve ayrıca iyi çalışır. Bayraklık cipsi tüm çerçeve oranları tutar; orta sınıf çipler DraStic veya daha düşük ayarlar.

** Android, iPhone ve PC arasında senkronize edebilir mi?**
Evet. Oyun tasarrufu herhangi bir emülatör tarafından okunabilir standart dosyalardır. Her cihazın kurtarma rehberi bir bulut-ened klasöründe, ve bir anda iki cihaz çalıştırmaktan kaçın.

**Browser vs. yerel emulation: hangisi daha iyi görünüyor?**
Yerel emulation, çoğunlukla ses geçliği ve gölge özgürlüğüne yol açıyor. WebAssembly çekirdeği piksel-kuddizedir; dönüş bazlı RPGler resimde hiçbir algılanamaz fark göstermemektedir.

** Ekran kontrolleri kötü hissediyor - şimdi ne?**
Turn-based RPGs neredeyse kontrollerden hiçbir şey talep ediyor ve sanal düğmeler biraz öğrenmeye mal oluyor. Eğer hala sizi rahatsız ederse, bir giriş seviyesi teleoskopik kontrolör tamamen sorunu ortadan kaldırır.

## 11. Yasal notlar 11.

- Emulator yazılımı yasaldır; bu makale ROM kaynaklarına işaret eder.
- Oyunlarlarınızı yasal olarak sahip olduğunuz kopyalardan karıştırın.
- Hack yamaları genellikle dağıtılabilir (yalnızca orijinal varlıklar) ve sadece modifikasyon verileri içerir - onları kendi temiz ROM'a uygulayın.
- Uygulamalı sürüm satın alma sürümlerini, geliştirmeyi desteklemek için resmi kanallar aracılığıyla satın alın.

---

Bu makale zamanla sürdürülmektedir. Yeni seçenekler, emülatör gelişmeler veya düzeltmeler hoş karşılanır.
