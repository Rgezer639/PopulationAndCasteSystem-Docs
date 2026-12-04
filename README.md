# PopulationAndCasteSystem-Docs
Mount &amp; Blade II: Bannerlord için C# / .NET ile geliştirilen nüfus, kast ekonomisi, Utility AI ve politika simülasyonu modunun mimari dokümantasyonu ve teknik vaka analizleri.

# Population and Caste System — Teknik Dokümantasyon ve Mimari Vitrin

**Mount & Blade II: Bannerlord** için **C# / .NET Framework 4.7.2** ile geliştirilen; yerleşke demografisi, toplumsal kast ekonomisi, genişletilebilir politika motoru ve **Utility AI (Fayda-Skor)** tabanlı otonom yönetim simülasyonu modunun mimari dokümantasyonu ve mühendislik vaka analizleridir.

> **Canlı Yayın (Nexus Mods):** [Population and Caste System](https://www.nexusmods.com/mountandblade2bannerlord/mods/12942)  


---

## Proje Özeti

Bannerlord'un standart yerleşke yönetimi, nüfusu ve toplumsal sınıfları soyut "Refah (Prosperity)" ve "Ocak (Hearth)" sayılarına indirger. **Population and Caste System**, oyunun mevcut `CampaignSystem` ve `GauntletUI` altyapısına dışarıdan entegre olarak her şehir, kale ve köy için yaşayan bir toplumsal katman simülasyonu ekler:

- **6 Toplumsal Sınıf ve Kültür Profilleri:** Şehir/kalelerde *Soylular, Tüccarlar, Zanaatkârlar, Avam*; köylerde *Özgür Köylüler ve Serfler*. Bilinmeyen üçüncü parti mod kültürleri için varsayılan geri dönüş (*fallback*) oranları.
- **Ekonomi, Vergi, Erzak ve Siyaset Entegrasyonu:** Oyunun 9 yerleşik hesaplama modelinin (`DefaultSettlementTaxModel`, `DefaultSettlementFoodModel`, `DefaultSettlementLoyaltyModel`, `DefaultSettlementSecurityModel`, `DefaultSettlementMilitiaModel`, `DefaultWorkshopModel`, `DefaultClanFinanceModel`, `DefaultClanPoliticsModel`, `DefaultPartySizeLimitModel`) kalıtımla genişletilmesi.
- **Veri Odaklı 13 Politika Sistemi:** Zıt politika çakışma korumalı, kayıt (Save) sistemine ve dinamik MVVM arayüzüne otomatik bağlanan merkezi `PolicyEngine` mimarisi.
- **15 Eylemli Utility AI Karar Motoru:** Yapay zeka lordlarının (ve oyuncunun otomasyona bıraktığı tımarların) vergi, politika ve askeriye kulvarlarında bütçe/nüfuz sınırlarını gözeterek kendi kendine karar alması.
- **Kuşatma ve Savunma Olayları:** Mutluluk ve refaha bağlı olarak kuşatma anında devreye giren zamanlayıcılı zanaatkâr/tüccar savunma olayları, köy sivil milis senkronizasyonu ve kuşatma sonrası sağ kalanların/el değiştiren şehirlerin güvenli yönetimi.
- **Opsiyonel DLC Uyumluluğu (`War Sails Patch`):** DLC'siz kullanıcıları çökertmemek için ayrı derlenen bağımsız adaptör projesi.

---

## Teknoloji Yığını ve Ölçek

| Kategori | Detay |
| --- | --- |
| **Dil ve Platform** | C# 7.3 · .NET Framework 4.7.2 |
| **Oyun Motoru API'leri** | `TaleWorlds.CampaignSystem`, `TaleWorlds.GauntletUI`, `TaleWorlds.SaveSystem` |
| **Enjeksiyon ve Arayüz** | Harmony (`0Harmony` — Runtime Postfix Patching), `Bannerlord.UIExtenderEx` (Prefab & ViewModel Mixin), MVVM |
| **Tersine Mühendislik** | `dnSpy` ile dokümantasyonu sınırlı derlenmiş kütüphanelerin (`TaleWorlds.CampaignSystem.dll`, `NavalDLC.dll`) analizi |
| **Yerelleştirme ve Veri** | `XmlDocument` tabanlı özel sözlük katmanı (`DilAsistanı`), `#if DEBUG` CSV veri dışa aktarımı ve AI karar günlüğü |
| **Geliştirme Süreci** | Ekim 2025 – Ekim 2026 (~1 yıl) · 16 arşivlenmiş sürüm (`V1.0.0`–`V1.1.1`) · 2 proje · 50+ sınıf (~6.800+ satır C#) |

---

## Sistem Mimarisi

Mod, sorumlulukların ayrılması ilkesiyle **6 katman** ve **1 bağımsız DLC uyumluluk projesi** üzerine kuruludur:

```mermaid
flowchart TB
    Entry["SubModule.cs (Giriş Noktası)<br/>Harmony PatchAll + UIExtenderEx + Model/Behavior Kaydı"]

    subgraph Core["Ana Mod (NufusModu)"]
        Behaviors["Behaviors Katmanı<br/>PopulationBehavior · PolicyEngine<br/>Siege & Noble Behaviors"]
        AI["Utility AI Katmanı<br/>PopulationAILogic · IAIAction (15 Eylem)<br/>AILogger (#if DEBUG)"]
        Models["Models Katmanı (12 Sınıf)<br/>DefaultPopulationModel · Economy · Happiness<br/>9 TaleWorlds Model Override"]
        Data["Veri & Kayıt Katmanı<br/>PopulationStats · SettlementPolicy<br/>PopulationSaveDefiner"]
        UI["UI & Patch Katmanı<br/>4 Harmony UI Patch · UIExtenderEx Mixin<br/>MVVM ViewModels (NufusPopupVM / DetailsVM)"]
        Helpers["Helpers Katmanı<br/>DilAsistanı (XML) · PolicyHelper<br/>TooltipHelper · DataExporter (#if DEBUG)"]
    end

    subgraph Adapter["Opsiyonel DLC Projesi (NufusModu.WarSailsPatch)"]
        Naval["NavalNufusPolitikaMixin<br/>NavalClanManagementVM Adaptörü"]
    end

    Entry --> Behaviors
    Entry --> Models
    Entry --> UI
    Behaviors --> AI
    Behaviors --> Models
    Behaviors --> Data
    AI --> Data
    Models --> Data
    UI --> Models
    UI --> Helpers
    Behaviors --> Helpers
    Naval -. "Ana Mod UI & Dil Bileşenlerini Yeniden Kullanır" .-> UI
    Naval -.-> Helpers
```

### Günlük Döngü (Daily Tick) Çalışma Sırası

Simülasyon tutarlılığı ve arayüzde gösterilen değerlerle gerçekleşen değerlerin sapmaması için her oyun gününde (`DailyTickSettlementEvent`) işlemler sabit bir sırayla yürütülür:

```mermaid
flowchart LR
    A["1. Güvenli Veri Çekimi<br/>TryGetValue (Eksikse Init + Return)"] --> B["2. Köy Sivil Milisi<br/>Sadece Villager Farkı + Militia Sync"]
    B --> C["3. Utility AI Motoru<br/>NPC veya IsAutoManaged Yerleşkeler"]
    C --> D["4. Nüfus Motoru<br/>FractionPool ile Küsürat Biriktirme"]
    D --> E["5. Politika Motoru<br/>Refah Transferi, Şantiye, Toplam Sync"]
    E --> F["6. Ekonomi & Mutluluk<br/>WealthShare + Sönümlemeli Güncelleme"]
```

---

## Öne Çıkan Mühendislik Çalışmaları

| Odak Alanı | Çözülen Problem | Detaylı İnceleme |
| --- | --- | --- |
| **Çalışma Sırası & Tutarlılık** | Günlük döngüde çakışan güncellemelerin önlenmesi, arayüz-motor senkronizasyonu ve dalgalanma amortisörü | [Mimari Dokümantasyon](docs/mimari.md) |
| **Utility AI Tasarımı** | 3 bağımsız kulvar, cooldown yönetimi, 200/50 nüfuz iflas kilitleri ve en fazla 2 acil politika sınırı | [Mimari Dokümantasyon](docs/mimari.md#utility-ai-karar-motoru) |
| **Veri Odaklı Doğrulama (QA)** | 9 test turu, 49 zaman serisi `.csv` raporu (393 yerleşke / 307 köy) ve 9.200+ satır AI karar günlüğü ile simülasyon testi | [Mimari Dokümantasyon](docs/mimari.md#8-veri-odakli-test-ve-teshis-araclari-if-debug) |
| **Canlı & Simülasyon Hataları** | Aşırı kalabalıkta sınıfsal çöküş, köy milis terhis çakışması ve `OverlayPatch` tooltip çökmesi | [Vaka Analizleri](docs/vaka-analizleri.md) |
| **Modüler DLC Uyumluluğu** | War Sails DLC ile değişen `ClanManagementVM` yapısının ana modu kırmadan ikinci projeyle çözülmesi | [Vaka Analizleri](docs/vaka-analizleri.md#vaka-3-war-sails-dlc-arayuz-kirilmasi-ve-adaptor-projesi) |
| **Sayısal Kararlılık** | Az nüfuslu sınıflarda `int` yuvarlama kaybının kalıcı küsurat havuzu (`FractionPool`) ile çözülmesi | [Vaka Analizleri](docs/vaka-analizleri.md#vaka-5-az-nufuslu-siniflarda-kusurat-kaybi-fractionpool) |
| **Yerelleştirme & Fallback** | Topluluğun tek XML dosyasıyla çeviri ekleyebilmesi için sıfırdan `DilAsistanı` + 3. parti mod geri dönüş zincirleri | [Mimari Dokümantasyon](docs/mimari.md#ozel-yerellestirme-katmani-dilasistani) |

---

## Detaylı Dokümantasyon

- [**Mimari ve Tasarım Kararları (`docs/mimari.md`)**](docs/mimari.md) — Katmanlar, Utility AI akışı, veri odaklı politika hattı, DLC adaptör yapısı ve seçilmiş izole kod kesitleri.
- [**Canlı Ortam ve Geliştirme Vaka Analizleri (`docs/vaka-analizleri.md`)**](docs/vaka-analizleri.md) — Geliştirme ve canlı topluluk sürecinde tespit edilip çözülen 6 somut teknik hata ve kök neden analizi.
- [**Sürüm Evrimi ve Değişiklik Günlüğü (`docs/surum-gecmisi.md`)**](docs/surum-gecmisi.md) — Mart 2026 (`V1.0.0`) ile Ekim 2026 (`V1.1.1`) arasındaki 16 sürümün mühendislik kronolojisi.

---

## Oyun İçi Arayüz Görüntüleri

<!-- Görselleri assets/ klasörüne yükledikten sonra aşağıdaki satırları dosya adlarına göre açabilirsin -->
<!--
![Yerleşke Politikaları ve Demografi Paneli](assets/politika-paneli.png)
![Sınıf Bazlı Vergi ve Mutluluk Kırılımı](assets/tooltip-kirilimi.png)
-->

*Güncel oyun içi ekran görüntüleri ve kurulum dosyaları [Nexus Mods sayfasında](https://www.nexusmods.com/mountandblade2bannerlord/mods/12942) yer almaktadır.*

---

## İndirme ve Kurulum

Modun derlenmiş sürümü ve opsiyonel War Sails yaması yalnızca resmi dağıtım sayfası üzerinden yayınlanmaktadır:

1. [Nexus Mods — Population and Caste System](https://www.nexusmods.com/mountandblade2bannerlord/mods/12942) sayfasından güncel sürümü indirin.
2. Ön gereksinimler: `Bannerlord.Harmony` ve `Bannerlord.UIExtenderEx`.
3. *War Sails (NavalDLC)* kullanıyorsanız opsiyonel `PopulationAndCasteSystem_WarSailsPatch` paketini ana moddan sonra yükleyin.

---

## Geliştirme Süreci ve Yapay Zeka Kullanımı

Bu proje, **yapay zeka destekli geliştirme (AI-assisted development)** yaklaşımıyla geliştirilmiştir. Şeffaflık adına sorumluluk dağılımı şu şekildedir:

- **Geliştirici Sorumluluğu (Tasarım, Mimari ve Doğrulama):** Sistem kurgusu (kast ekonomisi, politika havuzu, kuşatma savunma olayları, soylu asker çağrısı), sınıfların tek sorumluluk ilkesine göre ayrılması, MVVM veri akışının planlanması, günlük döngü (*Daily Tick*) sırası, `dnSpy` ile kapalı kütüphanelerin incelenmesi, harici kaynak araştırması, üretilen tüm kodların projeye eklenmeden önce incelenip revize edilmesi ve 9 test turu / 49 CSV raporuyla doğrulanması bizzat tarafımdan yürütülmüştür.
- **Yapay Zeka Araçlarının Rolü:** Büyük strateji oyunlarındaki hesaplama yaklaşımlarının karşılaştırılması, belirlenen mimari ve spesifikasyonlara uygun C# sınıf/metot taslaklarının ve tekrar eden arayüz/XML kodlarının hızlandırılması ile Türkçe/İngilizce dışındaki dil çevirilerinin hazırlanmasında yardımcı araç olarak kullanılmıştır.

## Kaynak Kod ve Teknik Değerlendirme Notu

Bu depo; modun **mimari dokümantasyonu, teknik vaka analizleri ve sürüm günlüğü** için hazırlanmıştır. Fikri mülkiyet ve resmi dağıtım bütünlüğünü korumak amacıyla tam kaynak kod herkese açık olarak paylaşılmamaktadır *(bakınız: [LICENSE](LICENSE))*.

**Staj / iş başvurusu ve teknik değerlendirme süreçlerinde** kaynak kod incelemesi (*code walkthrough*) talep eden mühendislik ekipleriyle tam kaynak kod özel olarak paylaşılabilir veya mülakat sırasında canlı olarak incelenebilir.

---

**Geliştirici:** Resul Gezer · [GitHub (@Rgezer639)](https://github.com/Rgezer639) · [Nexus Mods](https://www.nexusmods.com/mountandblade2bannerlord/mods/12942)
