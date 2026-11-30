# 08 — Proje tarama raporu (30 Kasım 2026)

Kapsam: tüm depo (`app/`, `src/`, `supabase/`, `scripts/`, `docs/`, `design/`, `prompts/`), yaklaşık 33 bin satır.
Yöntem: kodun okunması, otomatik kontroller (typecheck, lint, test, prettier, npm audit) ve rakip araştırması.

---

## 1. Özet

| Alan | Durum |
| --- | --- |
| TypeScript (`tsc --noEmit`) | ✅ Hatasız |
| ESLint | ✅ Hatasız |
| Jest | ✅ 26 dosya, 313 test geçti |
| Prettier | ⚠️ 6 dosya biçimsizdi (bu commit'te düzeltildi) |
| `npm audit` (yalnızca çalışma zamanı) | ⚠️ Geçişli bağımlılıklarda (decode-uri-component, glob, minimatch, node-forge) bilinen açıklar var. Hepsi build/CLI araçlarından geliyor, uygulamaya giren kodda değil. |
| RLS | ✅ 23 tablonun 23'ünde açık. Gizlilik bölgesi sunucu tarafında trigger ile kırpılıyor. |
| Gizli anahtarlar | ✅ ORS/Resend/webhook secret'ları Edge Function'da. İstemcide yalnızca `EXPO_PUBLIC_` değerleri var. |

**Genel değerlendirme:** Kod tabanı tek geliştirici ve MVP için alışılmışın üstünde temiz. Saf fonksiyonlar `src/lib` ve `supabase/functions/_shared` altında ayrılmış, testleri yazılmış. i18n disiplini iyi, token dışı renk yok, `any` kullanılmamış. En büyük riskler kodda değil, **ürün tarafında**: (1) sihirbazdaki bazı seçenekler gerçekte hiçbir şey yapmıyor, (2) paylaşım ve büyüme döngüsü zayıf, (3) ölçüm (analytics) yok, (4) rakiplerin 2026'da "tek dokunuşla rota" sunduğu bir pazarda 6 adımlı sihirbaz ağır kalıyor.

---

## 2. Kritik bulgular (öncelik sırasıyla)

### 2.1 🔴 Sihirbazın 4 seçeneği sunucuda yok sayılıyor
`app/route-wizard/step-5` ekranındaki şu anahtarlar kullanıcıya gösteriliyor, isteğe ekleniyor (`src/lib/wizard.ts`) ve şemada doğrulanıyor (`_shared/schema.ts`). Ancak puanlamada da ORS isteğinde de **hiç kullanılmıyor**:

| Seçenek | Arayüzde | Sunucuda |
| --- | --- | --- |
| `litStreets` (Aydınlık ve kalabalık yollar) | var | **yok** |
| `transitEnd` (Bitişte toplu taşıma durağı) | var | **yok** |
| `dog` (Köpekle yürüyüş) | var | **yok** |
| `bikeLanes` (Bisiklet yolu önceliği) | var | **yok** |
| `avoidTraffic`, `amenities`, `surface`, `stroller` | var | ✅ kullanılıyor |

**Etkisi:** Kullanıcı "akşam güvenliği" seçip karanlık bir rotaya yönlendirilebilir. Bu güven ve güvenlik sorunu. Ayrıca bu alanlar önbellek anahtarına girdiği için aynı sonucu farklı anahtarlarla tekrar üretip ORS kotasını boşa harcıyor.

**Öneri (kısa vadede biri, sonra diğeri):**
- Hemen: bu 4 seçeneği gizle ya da "Yakında" diye işaretle.
- Sonra uygula. Hepsi mevcut OSM içe aktarma altyapısıyla yapılabilir:
  - `litStreets`: OSM `lit=yes` yolları, puana bonus.
  - `bikeLanes`: `highway=cycleway` / `cycleway=*`, puana bonus.
  - `dog`: `green` ağırlığını artır.
  - `transitEnd`: bitiş noktasına en yakın `public_transport=station` / iskele / metro POI'si.

### 2.2 🟠 Paylaşımlarda bağlantı yok, büyüme döngüsü kopuk
`Share.share` 5 yerde kullanılıyor (rota sonucu, rota detayı, aktivite, profil, akış). Hepsi yalnızca düz metin gönderiyor ("… Rota uygulamasında keşfet."). Ne `rota://` derin bağlantısı ne de web adresi (universal/app link) var. Paylaşılan rotayı alan kişi onu açamıyor. Sosyal bir uygulamada bu, en ucuz kullanıcı kazanım kanalının kapalı olması demek.

**Öneri:** `rota.app/r/{id}` gibi bir alan adı al (GitHub Pages'te `docs/legal` zaten var). iOS `associatedDomains` ve Android `intentFilters` ekle. Uygulama yoksa mağazaya yönlendiren basit bir web önizleme sayfası koy (rota haritası + "Uygulamada aç"). Ek olarak `ShareCard` görselini rota paylaşımında da kullan.

### 2.3 🟠 Ölçüm yok
CLAUDE.md'de PostHog yazıyor ama paket kurulu değil, kodda da yok. `docs/01`'deki ana metrikler (haftalık aktif kullanıcı, kullanıcı başına aktivite, kurs tamamlama) şu an ölçülemiyor. Kapalı testten anlamlı bir öğrenme çıkması için bu şart.

**Öneri:** Kapalı testten önce PostHog'u (EU bulutu, KVKK için) ekle ve en az şu ~10 olayı gönder: `wizard_started`, `wizard_step_completed{n}`, `routes_generated{cached}`, `route_started`, `activity_saved`, `review_posted`, `follow`, `course_joined`, `course_day_completed`, `share`. Sihirbazın hangi adımında kullanıcı kaybedildiğini görmek tek başına bunu değerli kılıyor.

### 2.4 🟡 Canlı takipte yön tarifi ve yeniden rota yok
`docs/01` "Rotadan sapma uyarısı ve yeniden rota" diyor. Uyarı var ama yeniden rota yok. ORS isteğinde `instructions: false` olduğu için adım adım sesli yön tarifi de yok. Strava 2026'da sesli, adım adım navigasyonu ücretli abonelerine açtı. Şehir içi, yeni başlayan kitle için "50 m sonra sola dön" hızlı kazanılacak bir fark yaratır.

**Öneri:** `instructions: true` ile manevraları (Türkçe, `language: 'tr'`) sakla. `expo-speech` ile 30–50 m önceden söylet. Sapma 40 m'yi 30 sn geçerse "Rotaya dön" yönünü ya da yeniden üretimi teklif et.

### 2.5 🟡 Belge ile kod arasında tutarsızlıklar
- `TASKS.md`'de **P2.2c** `[ ]` görünüyor ama kodu `main`'e birleşmiş (commit `1277f39`). Cihazda doğrulanınca işaretle ya da notunu yaz.
- `docs/05`'teki gelir modeli "günde 5 rota" diyor, kodda `DAILY_LIMIT = 30`. Premium katmanı kodda hiç yok (bu MVP için doğru, ama belge bunu söylemeli).
- `src/types/database.ts` elle yazılmış (575 satır). `npm run db:types` komutu tanımlı ama üretilen dosya kullanılmıyor. Şema büyüdükçe tipler gerçek şemadan kayabilir. Öneri: üretilen dosyayı kullan, elle yazılanı yalnızca yardımcı tipler için tut.
- CLAUDE.md'deki `design/stitch/DESIGN.md` yolu yanlıştı (gerçek yol `bosphorus_kinetic/DESIGN.md`). Bu commit'te düzeltildi.

---

## 3. Kullanılabilirlik (UX) eksikleri

| # | Sorun | Yer | Öneri |
| --- | --- | --- | --- |
| U1 | Rota üretmek için 6 adım + yükleme ekranı gerekiyor. Rakipler tek dokunuşla öneri veriyor. | `app/route-wizard/*` | Ana haritaya **"Hızlı rota"** ekle: son tercihlerle (ya da profil varsayılanlarıyla) doğrudan `loading` ekranına git. Sihirbaz "Ayarları değiştir" olarak kalsın. |
| U2 | Rota kartı ikonları sunucudan gelen Türkçe etiket metnine bağlı (`'En manzaralı': 'landscape'`). Metin değişince ikon kaybolur, çok dil desteğini de kırar. | `RouteResultCard.tsx` | Sunucu `labelKey: 'scenic' \| 'flat' \| 'short' \| 'best'` döndürsün, metni istemci `tr.ts`'ten alsın. |
| U3 | Çevrimdışı durumu algılanmıyor (NetInfo yok). Ağ yokken sihirbaz/keşfet genel hata gösteriyor. | genel | `@react-native-community/netinfo` + üstte "Çevrimdışısın" şeridi. Yükleme kuyruğu zaten var, onu da kullanıcıya göster. |
| U4 | Kaydet sekmesi kayıt yokken bile her saniye yeniden çiziliyor (`setInterval`). | `app/(tabs)/record.tsx` | Zamanlayıcıyı yalnızca `session` varken çalıştır. `useNowSec` kancası zaten var, onu kullan. |
| U5 | Gizlilik bölgesi belgede "varsayılan açık" ama onboarding'de kurulmuyor. Kullanıcı Ayarlar'a gitmezse ilk aktivitesi evinin önünden başlayarak herkese görünebilir. | `onboarding.tsx` | Onboarding'in son adımında "Evinin çevresini gizle" (konum izniyle birlikte) teklif et, ya da ilk aktivite kaydında sor. |
| U6 | Rota sonucunda "Paylaş" yalnızca metin (bkz. 2.2). | `route-results.tsx` | Görsel + bağlantı. |
| U7 | GPX dışa/içe aktarma yok. Garmin/Apple Watch kullanıcıları rotayı saate aktaramıyor. | — | Rota detayına "GPX indir" ekle (saf fonksiyon, kolay test edilir). |
| U8 | Apple Health / Health Connect yok. Aktiviteler başka uygulamalarla senkron değil. | — | V2 listesinde. Kapalı testten sonra ilk eklenecekler arasında olmalı. |

Not: Her ekranda loading/boş/hata durumları büyük ölçüde var. Sihirbaz adımları ve canlı ekran yerel state kullandığı için ayrıca gerekmiyor.

---

## 4. Rakipler: ne yapıyorlar, Rota nerede duruyor?

| Uygulama | 2025–2026'da öne çıkanlar | Rota'ya göre |
| --- | --- | --- |
| **Strava** | Global Heatmap'e dayalı "senin için" rota önerileri, rota kartlarında gerçek fotoğraf ve topluluk etiketleri, çevrimdışı haritalar, aboneler için sesli adım adım navigasyon, doğal dil ile arama. Rota oluşturucu ve keşif ücretli (Pro). | Dev topluluk verisi. Ancak Türkçe değil, yeni başlayana yönelik değil, rota özellikleri ücretli. |
| **Komoot** | Kişisel ısı haritası (2026), yüzey türü dökümü, çevrimdışı kullanım, hava durumu, canlı takip. Cihaza rota göndermek artık ücretli (≈4,99 $/ay). Satın alma sonrası fiyat ve ekip tartışmaları yaşanıyor. | Doğa turu ağırlıklı. İstanbul'da da kullanıcı koleksiyonları var. |
| **AllTrails** | "Peak" üyeliği (≈80 $/yıl) ile yapay zekâ destekli özel rotalar, topluluk ısı haritası (patika kalabalığı), masaüstünde özel rota çizimi herkese ücretsiz. | Patika/doğa odaklı, şehir içi zayıf. |
| **Trail Router / RunGen / RunnrZ** | İstenen mesafede otomatik dönüşlü rota. Park/su kenarını tercih edip ana yollardan kaçınıyor. | Rota'nın sihirbazına en yakın rakipler. Ama sosyal katmanları, kursları ve Türkçe desteği yok. |
| **Yerel: Spor İstanbul (İBB)** | Mesafe, yükselti, zemin ve seviyeye göre sınıflandırılmış 15 koşu + 15 bisiklet rotası. | Rakipten çok **içerik ortağı** adayı. Bu rotaları seed içeriğe eklemek ya da iş birliği yapmak mantıklı. |
| **İsbike** | İstasyonlu bisiklet paylaşımı. | Entegrasyon fırsatı: bisiklet rotasının başı/sonunda en yakın İsbike istasyonu. |

**Rota'nın gerçek farkı:**
1. **Türkçe + İstanbul'a özel** (sahil/Boğaz manzara skoru, vapur/metro dönüşü).
2. **Sihirbaz + kurs entegrasyonu** ("bu antrenman için rota bul"). Rakiplerde bu ikili yok.
3. **Yeni başlayana ücretsiz.** Strava ve Komoot'un temel rota özellikleri ücretli. Bu, pazarlamanın ana mesajı olmalı.

**Rakiplere göre açıklar:** topluluk ısı haritası, çevrimdışı harita, adım adım navigasyon, saat/sağlık entegrasyonu, bağlantılı paylaşım.

---

## 5. Yapılan temizlik (bu commit)

- İçi dolu 13 klasördeki gereksiz `.gitkeep` dosyaları silindi (`app/events/.gitkeep` kaldı, klasör henüz boş).
- `design/stitch/BURAYA-KOY.txt` silindi (tasarımlar zaten yerleştirilmiş).
- 6 dosya Prettier ile biçimlendirildi (`supabase/functions/*`, `tsconfig.json`). Davranış değişmedi.
- CLAUDE.md'deki DESIGN.md yolu düzeltildi.

## 6. Onayınla atılabilecek / taşınabilecekler (henüz dokunulmadı)

| Öğe | Neden | Öneri |
| --- | --- | --- |
| `prompts/claude-code/*`, `prompts/stitch/*` (14 dosya) | Tamamlanmış adımların tarihî promptları. Claude'a her oturumda gereksiz bağlam sağlıyor. | `docs/arsiv/prompts/` altına taşı ya da sil (git geçmişinde kalır). P2.3 ve P3.1 promptları hâlâ işe yarar, onları tut. |
| `BASLA.md` | Başlangıç paketi talimatı, artık güncel değil (proje Faz 2'de). | Sil ya da kısa bir `README.md`'ye dönüştür (kurulum + komutlar). Depoda README yok. |
| `*.web.tsx` (5 dosya) + `react-native-web`, `react-dom` | Yalnızca tarayıcı önizlemesi için. Mobil üründe kullanılmıyor. | Web önizlemesini kullanmıyorsan kaldır. Kullanıyorsan kalsın (bakım maliyeti düşük). |
| `zod` (`dependencies`) | İstemci kodunda kullanılmıyor. Yalnızca Jest'te `_shared/schema.ts` testleri için gerekli. | `devDependencies`'e taşı. |
| `supabase/functions/*/deno.json` | Her fonksiyonda tekrar eden import haritası. | Ortak `supabase/functions/deno.json` (Supabase CLI destekliyor). |

---

## 7. Önerilen yol haritası

**Hemen (kapalı testten önce, ~1 hafta)**
1. Çalışmayan 4 sihirbaz seçeneğini gizle (2.1).
2. PostHog + 10 temel olay (2.3).
3. Onboarding'de gizlilik bölgesi (U5).
4. Sentry DSN + kapalı test build'leri (`TASKS.md`'de zaten var).
5. Kaydet sekmesindeki gereksiz yeniden çizimi düzelt (U4).

**Kapalı test sırasında (2–3 hafta)**
6. "Hızlı rota" tek dokunuş (U1).
7. Bağlantılı paylaşım + web önizleme sayfası (2.2).
8. Etiket anahtarı (`labelKey`) ve çevrimdışı şeridi (U2, U3).
9. `litStreets` / `bikeLanes` / `transitEnd` uygulaması (2.1).

**Yayın öncesi (P3.1)**
10. Fotoğraf depoları imzalı URL'ye, e-posta doğrulama açık (`TASKS.md`'de var).
11. Sesli adım adım yön tarifi (2.4).
12. GPX dışa aktarma (U7).

**Yayından sonra**
13. Topluluk ısı haritası (kendi aktivitelerinden, PostGIS ile `ST_SnapToGrid` ızgarası), Health/Health Connect, çevrimdışı harita (premium), Spor İstanbul/İsbike iş birlikleri, etkinlikler ve meydan okumalar (P2.3).

---

## Kaynaklar (rakip araştırması)
- [Strava route discovery revamp — 9to5Mac, Ekim 2026](https://9to5mac.com/2026/10/22/strava-revamps-route-discovery-with-smarter-search-offline-improvements-more/)
- [Strava AI routes — GearJunkie](https://gearjunkie.com/technology/strava-updates-2025-ai-routes)
- [Strava hiking/offline/navigation — T3](https://www.t3.com/active/hiking-walking/strava-hiking-updates-1026)
- [Komoot — What's new](https://komoot.com/whats-new)
- [Komoot cihaza gönderim ücreti — BikeRadar](https://www.bikeradar.com/news/new-komoot-users-send-to-devices)
- [AllTrails Peak — TechCrunch](https://techcrunch.com/2025/05/12/alltrails-debuts-a-80-year-membership-that-includes-ai-powered-smart-routes)
- [AllTrails üyelik güncellemeleri — Kasım 2025](https://support.alltrails.com/hc/en-us/articles/42701770204820-Membership-updates-Nov-2025)
- [Trail Router — App Store](https://apps.apple.com/us/app/-/id1500479574)
- [RunGen — App Store](https://apps.apple.com/us/app/id1514017009)
- [İstanbul'un spor rotaları haritada — Fanatik](https://www.fanatik.com.tr/istanbulun-spor-rotalari-haritada-yerini-aldi-2522903)
- [İstanbul koşu rotaları — Habertürk](https://www.haberturk.com/yeni-baslayanlar-da-profesyoneller-de-buralarda-kosuyor-istanbul-da-kosu-yapmak-icin-tercih-edebileceginiz-en-iyi-rotalar-3893405)
- [İsbike — istanbul.com](https://istanbul.com/tr/blog/personal-transportation-options/istanbul-bike-rental)
