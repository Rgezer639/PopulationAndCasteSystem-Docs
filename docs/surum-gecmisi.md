# Sürüm Geçmişi ve Mühendislik Evrimi (`V1.0.0` – `V1.1.1`)

Bu kronoloji, **Ekim 2025**'te başlatılan projenin büyüyüp modülerleşmesiyle birlikte **Mart 2026 (`V1.0.0`)** itibarıyla düzenli olarak arşivlenen 16 sürümün temel mimari dönüm noktalarını ve hata çözümlerini özetler.

---

### `V1.1.1` — 3 Ekim 2026
- **Düzeltme (Milis Kapasite & Terhis):** Köylere eklenen sivil savunmacıların oyun motorunda kapasite aşımı yaratarak yerleşkenin profesyonel milislerini terhis etmesine yol açan mekanik hata çözüldü; sivil ve profesyonel milislerin birlikte korunması sağlandı.

### `V1.1.0` — 12 Eylül – 2 Ekim 2026
- **Mimari (War Sails DLC Adaptörü):** War Sails (`NavalDLC`) aktifken `ClanManagementVM` yerine `NavalClanManagementVM` kullanılması nedeniyle oluşan arayüz uyumsuzluğu, ana projeden bağımsız `NufusModu.WarSailsPatch` projesiyle çözüldü.
- **Dinamik Soylu Kapasitesi:** Soylular için toplam nüfusun binde 3,2'si taban değer + Kışla seviyesi, Refah, Vali Zekası ve Klan Seviyesi bonuslarına dayalı `NobleCapacityBreakdown` modeli ve tooltip kırılımı eklendi.
- **Üçüncü Parti Kültür Desteği:** Tanımlı olmayan mod kültürleri için varsayılan kast dağılım oranları eklendi.
- **AI Savaş Seferberliği Fonu:** Krallıklar savaşa girdiğinde (`WarDeclared`) AI klanlarının ordu kurabilmesi için 40 gün cooldown'lu soylu bazlı nüfuz fonu eklendi.
- **Dengeleme:** Küresel büyüme çarpanı (`GlobalGrowthMultiplier`) merkezileştirildi; köy başlangıç nüfusu (`Hearth * 2.5`), büyüme hızı ve maden/at köyleri için +%50 katma değer vergisi dengelendi.

### `V1.0.12` — 21 – 27 Ağustos 2026
- **Özel Yerelleştirme Motoru (`DilAsistanı`):** Çok dilli destek ve topluluk çevirilerini tek dosyaya indirmek için `XmlDocument` + `Dictionary` önbellekli özel çeviri sınıfı yazıldı; tüm proje bu sisteme geçirildi.
- **7 Yabancı Dil Desteği:** Türkçe varsayılanına ek olarak İngilizce, Almanca, Fransızca, İspanyolca, İtalyanca, Rusça ve Basitleştirilmiş Çince çeviri dosyaları eklendi.
- **Oyuncu İçin AI Otomasyonu:** Oyuncunun kendi tımarlarını yapay zekaya devredebilmesi için `IsAutoManaged` özelliği ve detay paneline aç/kapa butonu eklendi.
- **Canlı Yayın:** Mod Nexus Mods üzerinde yayınlandı.

### `V1.0.11` — 12 – 20 Ağustos 2026
- **Utility AI Karar Motoru:** `IAIAction` arayüzü ve `PopulationAILogic` orkestratörü ile vergi, politika (askeri, ekonomik, göç, sınıf atlama) ve elit soylu asker toplama eylemlerinden oluşan 15 sınıflı yapay zeka motoru geliştirildi.
- **Kontrollü Çoklu Seçim & Bütçe Kilitleri:** Aynı anda en fazla 2 acil politika sınırı, 200 Nüfuz açma / 50 Nüfuz acil kapatma kilitleri eklendi.
- **Teşhis Altyapısı:** `#if DEBUG` altında `AILogger` ve tüm haritayı kapsayan CSV rapor çıktısı (`PopulationDataExporter`) genişletildi.
- **Küsurat Havuzu (`FractionPool`):** Az nüfuslu sınıfların günlük ondalık büyümesinin `int` yuvarlamasıyla yok olması engellendi.
- **Kültürel Demografi & Denge:** Vlandia, Kuzait vb. ülkelere özgü başlangıç demografi profilleri, başlangıç kapasitesi güvenlik valfi (%90) ve refah düşüşü güvenlik valfi eklendi.
- **Düzeltme:** AI motorunun yalnızca köylerde tetiklenmesine yol açan döngü kapsam (*scope*) hatası giderildi.

### `V1.0.10` — 1 Temmuz – 12 Ağustos 2026
- **Simülasyon Kararlılığı Test Aşaması:** AI motoru yazılmadan önce harita dengesini doğrulamak için geçici AI kilidi uygulandı; eski `PopulationModManager` kaldırılıp doğrudan `TryGetValue` güvenliğine geçildi.
- **Köylü Direnişi & Kapasite Kalkanı:** `PopulationPartySizeLimitModel` yazıldı; köy savunmacıları günlük döngüde fiziksel milis birliğine bağlandı.
- **Ekonomi ve Savaş Travması:** Vergi hesabına dinamik nüfus doygunluk çarpanı, kapasiteye yaklaştıkça frenleyen boşluk çarpanı ve kuşatma/yağma mutluluk travması eklendi.
- **Düzeltmeler:** Yağma kaybı `VillageBeingRaided` → `VillageLooted` olayına taşındı; yağmalanan köydeki "hayalet vergi" ve kuşatma/yağma sonrası **nüfusun 4'e katlanması bug'ı** giderildi.

### `V1.0.9` — 28 Mayıs – 27 Haziran 2026
- **Bina Vergi Çarpanları:** Şehirlerde Vergi Dairesi, kalelerde Zanaatkâr Konaklaması binalarına seviye başına +%5 vergi etkisi ve bina tooltip yaması eklendi.
- **Paylaşımlı Asker Toplama Motoru:** Soylulardan altın ve nüfuz karşılığı elit asker toplama mantığı, ileride AI tarafından da çağrılabilecek ayrı bir metoda (`ExecuteNobleDraft`) ayrıldı.

### `V1.0.8` — 26 – 27 Mayıs 2026
- **Sosyal Hareketlilik & Soylular:** Sınıflar arası göç/atlama sağlayan 6 politika, soylulardan %25 elit asker çağırma paneli, soyluların yerleşke bazlı nüfuz etkisi ve politikaların günlük nüfuz bakım maliyeti eklendi.
- **Arayüz İyileştirmesi:** Mutluluk sönümleme farkı (*İstikrar Direnci*) tooltip'lere eklendi; 3 kademeli vergi mutluluk etkisi dengelendi.

### `V1.0.7` — 23 – 26 Mayıs 2026
- **Veri Odaklı Politika Altyapısı:** `SettlementPolicy` enum'ı, `PopulationSaveDefiner` kayıt desteği, `PolicyHelper`, `PolicyEngine` ve dinamik `GridWidget` buton listesi kuruldu.
- **Kuşatma Savunma Olayları:** Zamanlayıcılı `ArtisanSiegeDefenseBehavior` ve `MerchantSiegeDefenseBehavior` tüm yerleşkeler için genelleştirildi; kuşatma sonrası terhis ve şehir el değiştirdiğinde yeni milislerin silinmesini önleyen `_originalOwners` koruması eklendi.
- **Veri Modeli Refaktörü:** Sınıf sayıları *hane bazından* doğrudan *kişi bazına* geçirildi.
- **Sınıf Öznitelikleri:** Zanaatkâr atölye hızı (`PopulationWorkshopModel`) ve elit milis bonusu, tüccar gümrük tarifesi ve mutsuzluk kaçakçılığı (`PopulationSecurityModel`) eklendi.

### `V1.0.0` – `V1.0.6` — 2 Mart – 23 Mayıs 2026
- **Temel Çekirdek ve Katmanlama:** İlk çalışan prototipten (`V1.0.0`, 16 düz dosya) katmanlı klasör yapısına (`V1.0.2+`) geçiş yapıldı.
- **Hesaplama ve Arayüz Altyapısı:** 5 temel günlük nüfus değişim bileşeni, 3 kademeli vergi formülü, üretim türüne göre köy/şehir barınma kapasitesi modelleri, `OverlayPatch` / `ClanScreenPatch` / `TownManagementVMPatch` yamaları ve GauntletUI politika paneli oluşturuldu.
