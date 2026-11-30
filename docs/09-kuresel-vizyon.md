# 09 — Küresel vizyon: "Yol üstünde ne göreceğini bil"

Tarih: 30 Kasım 2026. Durum: fikir değerlendirmesi, henüz kod yok.

## Fikir
Kullanıcı bir rota seçtiğinde, o rotanın üzerinde ya da yakınında **ne göreceğini** fotoğraflarıyla görür:
- İstanbul, Beşiktaş: Kartal heykeli
- Ankara: ünlü küçük heykeller
- Paris, Roma ve benzeri turist şehirleri: anıtlar, sokak sanatı, meydanlar

Hedef kitle bu sayede İstanbul'daki yeni başlayan sporcudan **her ülkeden yürüyen, koşan ve gezen herkese, turistler dahil** genişler.

## Değerlendirme: olur mu?
**Evet, olur. Mevcut altyapı buna şaşırtıcı derecede yakın.** Ama "dünya çapı" bir tasarım kararı değil, bir **ölçekleme sırası** meselesi.

### Neden olabilir
1. **Veri bedava ve dünya çapında hazır.** OpenStreetMap'te heykel ve anıtlar etiketli: `tourism=artwork` (`artwork_type=statue/sculpture/mural`), `historic=monument/memorial`, `tourism=attraction`, `tourism=viewpoint`. Bunların çoğunda bir `wikidata=Q…` etiketi var. Wikidata da fotoğrafı (P18, Wikimedia Commons), birçok dilde adı ve kısa açıklamayı veriyor. Yani her yeni şehirde içerik **otomatik olarak** gelir; ilk gün boş bir uygulama olmaz.
2. **Altyapının yarısı hazır.** `osm_features` tablosu, `historic` kategorisi, `poisNearRoute()` (rota çevresinde 50 m tampon) ve rota detayındaki fotoğraf altyapısı zaten var. Yeni bir kategori (`landmark`) ve birkaç kolon (`wikidata`, `image_url`, `image_credit`) eklemek gerekiyor.
3. **Ayrıştırıcı bir özellik.** Komoot'un "Highlights" özelliği buna en yakın şey: kullanıcı fotoğraflı noktalar. Ama doğa odaklı ve şehirde zayıf. GPSmyCity gibi şehir turu uygulamaları ise spor/rota üretimi yapmıyor. **"45 dakikalık koşu istiyorum ve yolda görülecek şeyler olsun"** diyebileceğin bir uygulama piyasada yok gibi.
4. **Turist kullanım senaryosu güçlü.** "Otelimden 1 saatlik yürüyüş, 5 simge yerden geçsin" isteği. Sesli rehber de `expo-speech` ile kullanıcının dilinde kısa Wikipedia özeti okuyarak yapılabilir.

### Nerede zorlanırsın (gerçekçi riskler)
| Risk | Neden | Çözüm |
| --- | --- | --- |
| **Rota motoru kotası** | ORS ücretsiz katmanı günlük ve dakikalık kotalı. Dünya ölçeğinde yetmez. | Kendi sunucun: ORS, GraphHopper ya da Valhalla. Önce Türkiye extract'ı, sonra Avrupa. |
| **OSM verisi** | Şu an 120 karoluk İstanbul içe aktarması (`scripts/osm-import.mjs`). Dünyayı bu şekilde yüklemek mümkün değil. | Kullanıcı yeni bir bölgede istediğinde o karoyu otomatik içe aktar (önbellekli). Büyüyünce `osm2pgsql` + bölge extract'ları (Geofabrik). |
| **Fotoğraf lisansı** | Wikimedia fotoğrafları CC lisanslı, **atıf zorunlu**. Ayrıca bazı ülkelerde (ör. Fransa) heykel/bina fotoğraflarında "panorama özgürlüğü" kısıtlı. | Her fotoğrafta yazar ve lisans göster. Kullanıcı fotoğraflarında kullanım koşullarına izin maddesi ekle. |
| **Dil** | Arayüz şu an yalnızca Türkçe. Sunucu bazı etiketleri Türkçe metin olarak döndürüyor. | `expo-localization` + i18next. Sunucu metin değil anahtar döndürsün (bkz. CLAUDE.md "Bilinen önemli sorunlar" madde 5). |
| **Hukuk** | KVKK + GDPR (AB), ABD'de eyalet yasaları. Open-Meteo'nun ticari lisansı. | Gizlilik politikasını çok bölgeli yaz, veriyi AB bölgesinde tut. |
| **Odak kaybı** | Hem Strava'ya hem tur rehberine rakip olmak tek kişi için çok büyük bir iş. | Sırayı koru (aşağıda). Önce İstanbul'da "yol üstünde göreceklerin" özelliğini kanıtla. |

## Önerilen sıra
1. **İstanbul'da kanıtla (G1–G3):** simge yerler + fotoğraf + "Keşif turu" rota türü. Puanlamaya `landmark` ağırlığı ekle. Ölçüt: keşif turu seçen kullanıcıların rotayı tamamlama oranı.
2. **Çok dil + ikinci şehir (G4–G5):** Ankara veya İzmir. Amaç, veri hattının elle müdahale olmadan yeni bir şehirde çalıştığını göstermek.
3. **Altyapı (G6):** kendi yönlendirme sunucun, isteğe bağlı OSM verisi.
4. **Turist şehirleri (G7):** önce Türkiye'ye gelen turistler (İngilizce, Almanca, Rusça, Arapça), sonra Avrupa'nın yürüyüş şehirleri.

## Teknik taslak (G1)
- Migration: `osm_features.category` içine `landmark` ekle. Yeni kolonlar: `wikidata text`, `image_url text`, `image_credit text`, `names jsonb` (dil → ad).
- `osm-import.mjs`: yukarıdaki etiketleri çek. Ardından Wikidata'dan toplu olarak (bir sorguda 50 kimlik) P18 görseli ve çok dilli adı al, sunucu tarafında önbellekle.
- `_shared/osm.ts`: `landmarksNearRoute()` (≤ 50 m) ve `RouteOption.landmarks[]`.
- `scoring.ts`: "keşif" seçiliyse `landmark` ağırlığı +3 ve seçilen tür ×2.
- İstemci: rota detayı ve sonuç kartında yatay "Yol üstünde göreceklerin" şeridi (fotoğraf + ad + atıf), haritada işaretçiler.
