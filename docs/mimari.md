# Mimari ve Tasarım Kararları

Bu belge, **Population and Caste System** projesinin katmanlı mimarisini, çalışma sırası (*execution order*) tasarımını, **Utility AI** karar motorunu, veri odaklı politika hattını ve DLC uyumluluk adaptörünü özetler.

---

## 1. Katmanlı Proje Yapısı

Proje, ilk sürümlerdeki düz dosya düzeninden (`V1.0.0`, 16 dosya) sorumluluk alanlarına göre ayrılmış 6 katmanlı yapıya ve ikinci bir uyumluluk projesine (`V1.1.1`, 2 proje, 50+ dosya) evrilmiştir:

```text
NufusModu.sln
├── NufusModu/                          # Ana mod projesi (.NET Framework 4.7.2)
│   ├── SubModule.cs                    # Harmony PatchAll, UIExtenderEx ve Campaign kayıtları
│   ├── PopulationStats.cs              # Yerleşke veri modeli, enum tanımları ve vergi durumu
│   ├── PopulationSaveDefiner.cs        # TaleWorlds SaveSystem tip ve koleksiyon tanımları
│   ├── Behaviors/                      # Oyun yaşam döngüsü olayları ve PolicyEngine
│   ├── Models/                         # 9 TaleWorlds Model override + 3 çekirdek simülasyon modeli
│   ├── AI/                             # IAIAction arayüzü, PopulationAILogic ve 15 karar sınıfı
│   ├── Patches/                        # 4 Harmony UI yaması + UIExtenderEx PrefabExtension
│   ├── ViewModels/                     # GauntletUI MVVM ViewModel sınıfları ve Clan Mixin
│   └── Helpers/                        # DilAsistanı, PolicyHelper, TooltipHelper, DataExporter
└── NufusModu.WarSailsPatch/            # Opsiyonel NavalDLC arayüz adaptör projesi
    ├── SubModule.cs                    # Bağımsız UIExtenderEx kaydı
    └── NavalNufusPolitikaMixin.cs      # NavalClanManagementVM entegrasyonu
```

---

## 2. Günlük Döngü (Daily Tick) ve Çalışma Sırası

Bannerlord'da `DailyTickSettlementEvent` her yerleşke için oyun günü dönümünde tetiklenir. Nüfus, politika, ekonomi ve mutluluk birbirine bağımlı olduğundan, bu sistemlerin farklı sıralarda çalışması veya aynı gün içinde veriyi eşzamanlı değiştirmesi arayüz ile arka plan arasında tutarsızlık yaratır.

`PopulationBehavior.OnDailyTickSettlement` metodu bu akışı tek merkezde deterministik sıraya bağlar:

```csharp
private void OnDailyTickSettlement(Settlement settlement)
{
    if (!settlement.IsTown && !settlement.IsCastle && !settlement.IsVillage) return;

    // 1. KeyNotFoundException önleyici güvenli veri çekimi
    if (!PopulationData.TryGetValue(settlement, out PopulationStats stats))
    {
        AddSettlementToData(settlement);
        return;
    }

    // 2. Köy sivil milis senkronizasyonu (yalnızca fark kadar güncelleme)
    // 3. Utility AI karar motoru (NPC yerleşkeleri veya oyuncu otomasyonu açıksa)
    // 4. Nüfus motoru: Arayüzde gösterilen mevcut şartlarla nüfusu güncelle
    _populationModel.UpdateAllClassPopulations(settlement, stats);

    // 5. Politika motoru: Refah transferi, şantiye genişletmesi ve toplam nüfus eşitliği
    PolicyEngine.ApplyDailyPolicyEffects(settlement, stats);

    // 6. Ekonomi ve mutluluk motoru: Güncel nüfusa göre yeni refah payı ve mutluluk trendi
    var shares = PopulationEconomyModel.CalculateWealthShares(settlement, stats);
    _happinessModel.UpdateHappiness(settlement, stats, shares);
}
```

### Tasarım İlkeleri
- **Tek Doğruluk Kaynağı (Single Source of Truth):** Hesaplama modelleri (`DefaultPopulationModel`, `PopulationTaxModel`, `PopulationEconomyModel`) sonuçları `TownCapacityBreakdown`, `VillageCapacityBreakdown`, `NobleCapacityBreakdown`, `ClassTaxes` ve `WealthShare` gibi **DTO `struct`** yapılarıyla döndürür. Arayüz (`PopulationTooltipHelper` ve ViewModel'ler) sıfır matematik yapar; yalnızca bu paketleri ekrana basar.
- **Dalgalanma Amortisörü:** Sadakat ve güvenlikteki küçük ondalık oynamaların şehir/köy kapasitesini her gün oynatarak aşırı kalabalık eşiğini titretmesini önlemek için net kapasite şehirlerde 50'nin, köylerde 10'un katlarına yuvarlanır.

---

## 3. Utility AI Karar Motoru

Yapay zeka lordlarının (ve oyuncunun `IsAutoManaged` ile otomasyona devrettiği tımarların) mod mekaniklerini bilinçli yönetebilmesi için **Strategy Pattern** tabanlı bir **Utility AI** motoru kurulmuştur.

```mermaid
flowchart TD
    Tick["OnDailyTickSettlement"] --> Auth{"NPC Yerleşkesi mi?<br/>veya IsAutoManaged?"}
    Auth -- "Köy ise bağlı şehrin<br/>IsAutoManaged ayarını miras alır" --> Logic["PopulationAILogic.EvaluateAndExecute"]
    Logic --> L1["Vergi Kulvarı (7 Gün Cooldown)<br/>ManageTaxesAction"]
    Logic --> L2["Politika Kulvarı (7 Gün Cooldown)<br/>13 Politika Aksiyonu"]
    Logic --> L3["Askeriye Kulvarı (1 Gün Cooldown)<br/>RecruitNobleTroopsAction"]

    L2 --> Rank["Skor > 0 Olanları Sırala<br/>(OrderByDescending)"]
    Rank --> Cap["Kontrollü Çoklu Seçim<br/>En fazla 2 eylem · 2. eylem için Skor >= 50"]
    L1 --> Log["AILogger (#if DEBUG)"]
    Cap --> Log
    L3 --> Log
```

### Ortak Eylem Sözleşmesi (`IAIAction`)

Her karar sınıfı kendi kulvarını, 0–100 arası aciliyet/fayda skorunu ve icra mantığını izole biçimde taşır:

```csharp
public enum AIActionCategory { Tax, Policy, Military }

public interface IAIAction
{
    string ActionName { get; }
    AIActionCategory Category { get; }
    float GetUtilityScore(Settlement settlement, PopulationStats stats);
    void Execute(Settlement settlement, PopulationStats stats);
}
```

### Denge ve Siyasi İflas Korumaları
- **Bağımsız Kulvarlar ve Bekleme Süreleri:** Vergi (7 gün), Politika (7 gün) ve Askeriye (1 gün) kulvarları birbirini bloklamaz (`SettlementCooldowns`).
- **Siyasi İflas (Nüfuz) Kilitleri:** Yapay zeka lordlarının krallık oylamalarından düşmemesi için yeni politika açma eşiği `200 Nüfuz` olarak kilitlenmiştir. Nüfuz `50`'nin altına düştüğünde nüfuz tüketen politikalar yüksek aciliyet skoru (`+80`) üreterek kendini kapatır.
- **Kontrollü Çoklu Politika:** Kriz anlarında tek kararla sınırlı kalmamak için en yüksek skorlu eylem çalışır; ikinci bir eylem yalnızca aciliyet skoru `>= 50` ise aynı gün devreye girer (`maxPoliciesAtOnce = 2`).
- **Savaş Seferberliği Fonu:** Krallıklar savaşa girdiğinde (`WarDeclared`), AI klanlarının ordu kurabilmesi için 40 gün bekleme süreli (`LastWarFundTime`) soylu bazlı nüfuz fonu tanımlanmıştır.

---

## 4. Veri Odaklı Politika ve Kayıt Sistemi

Politika altyapısı, yeni bir politika eklerken UI veya Save sistemine tekrar kod yazmayı gerektirmeyecek şekilde (**Open/Closed** prensibine yakın) tasarlanmıştır:

1. **`PopulationStats.cs`:** `SettlementPolicy` enum'ına yeni kimlik eklenir. `PopulationSaveDefiner` (`SaveableTypeDefiner`) hem enum tipini hem `List<SettlementPolicy>` koleksiyonunu otomatik serileştirir.
2. **`PolicyHelper.cs`:** Başlık ve tooltip açıklaması merkezi `switch` üzerinden `DilAsistanı` anahtarlarına bağlanır.
3. **`PolicyEngine.cs`:** Politikanın türüne göre izin kontrolü (*Gatekeeper*, ör. `CanTaxNobles`), pasif çarpan (`GetHappinessPolicyEffect`, `GetTaxPolicyEffect`, `GetInfluencePolicyEffect`) veya günlük fiziksel işlem (`ApplyDailyPolicyEffects`) eklenir.
4. **Otomatik Arayüz Yansıması:** `NufusPopupVM.RefreshPoliciesList()` metodu `Enum.GetValues(typeof(SettlementPolicy))` üzerinden sol paneldeki `GridWidget` butonlarını, seçili durumlarını ve tooltip'lerini otomatik üretir. Zıt politikalar (`Conscription` ↔ `Demobilization`, `KentselIskan` ↔ `KirsalaDonus`) seçim anında birbirini otomatik kapatır.

---

## 5. Sayısal Kararlılık: Küsurat Havuzu (`FractionPool`)

Soylular gibi nüfusu az olan sınıfların günlük büyümesi çoğu zaman `0.15 – 0.40` aralığında kalır. Doğrudan `int` dönüşümü yapıldığında bu artışlar her gün sıfıra yuvarlanıp yok olur. Bunu önlemek için her sınıfın kayıt dosyasına kaydedilen bir küsurat havuzu bulunur:

```csharp
stats.NobleFractionPool += CalculateClassDailyChange(settlement.Town, stats, PopClass.Noble);
int nobleChange = (int)stats.NobleFractionPool;
stats.Nobles = Math.Max(0, stats.Nobles + nobleChange);
stats.NobleFractionPool -= nobleChange; // Kalan küsurat ertesi güne aktarılır
```

Benzer şekilde mutluluk değişiminde `PopulationHappinessModel.CalculateDampedChange` fonksiyonu 0 ve 100 sınırlarına yaklaştıkça değişimi sönümler; ham değişim ile sönümlenmiş değişim arasındaki fark oyuncuya tooltip içinde *"İstikrar Direnci"* olarak şeffaf biçimde raporlanır.

---

## 6. Opsiyonel DLC Adaptör Mimarisi (`NufusModu.WarSailsPatch`)

*War Sails (`NavalDLC`)* eklentisi, oyunun standart Klan ekranı ViewModel'ini (`ClanManagementVM`) kendi sınıfıyla (`NavalClanManagementVM`) değiştirir.

- Ana moda doğrudan `NavalDLC.dll` referansı eklemek, DLC sahibi olmayan oyuncularda açılış çökmesine yol açar.
- Çözüm olarak ikinci ve hafif bir proje (`NufusModu.WarSailsPatch`) oluşturulmuş; `SubModule.xml` üzerinden yalnızca hem `PopulationAndCasteSystem` hem `NavalDLC` aktifse yüklenmesi sağlanmıştır.

```csharp
[ViewModelMixin("RefreshValues")]
public class NavalNufusPolitikaMixin : BaseViewModelMixin<NavalClanManagementVM>
{
    [DataSourceProperty]
    public string NufusPolitikaButonText =>
        NufusModu.Helpers.DilAsistanı.GetMetin("nfs_clan_btn", "Nüfus Politikaları").ToString();

    [DataSourceMethod]
    public void ExecuteSelectNufusPolitikalari()
    {
        // Ana moddaki NufusPopupVM ve NufusPolitikaPanel XML'i kod tekrarı olmadan açılır
    }
}
```

---

## 7. Özel Yerelleştirme Katmanı (`DilAsistanı`)

Uluslararası topluluktan (Çince, Portekizce vb.) gelen çeviri taleplerini ve farklı dil XML yapılarındaki uyumsuzlukları basitleştirmek için `DilAsistanı` sıfırdan yazılmıştır:

```csharp
public static TextObject GetMetin(string id, string varsayilanTurkce)
{
    string aktifDil = BannerlordConfig.Language;

    if (_ceviriHavuzu == null || _sonYuklenenDil != aktifDil)
    {
        _ceviriHavuzu = new Dictionary<string, string>();
        _sonYuklenenDil = aktifDil;
        string xmlYolu = BasePath.Name + $"Modules/PopulationAndCasteSystem/ModuleData/Languages/{aktifDil}/std_nufus_strings_xml.xml";

        if (File.Exists(xmlYolu))
        {
            try { /* XML '//string' düğümleri Dictionary<string, string> havuzuna yüklenir */ }
            catch { /* Bozuk XML oyun çökmesine yol açmaz */ }
        }
    }

    return _ceviriHavuzu.TryGetValue(id, out string ceviri)
        ? new TextObject(ceviri)
        : new TextObject(varsayilanTurkce);
}
```

- Dil değişikliği algılandığında sözlük önbelleği tek seferde yenilenir.
- Çeviri dosyası eksik, bozuk veya bir anahtar çevrilmemişse oyun çökmez; doğrudan varsayılan Türkçe metne düşer (*graceful fallback*).
- Oyuncular yalnızca tek bir `std_nufus_strings_xml.xml` dosyasını kopyalayıp çevirerek yeni dil desteği ekleyebilir.

---

## 8. Veri Odaklı Test ve Teşhis Araçları (`#if DEBUG`)

Simülasyon dengesi tahmine bırakılmadan **9 ayrı kontrollü test turunda** toplanan **49 zaman serisi `.csv` raporu** ve **9.200+ satır AI karar günlüğü** ile doğrulanmıştır:

- **`PopulationDataExporter`:** Oyun içi geliştirici konsoluna eklenen komutlarla tüm Kalradya haritasındaki **393 yerleşkenin** (28 metrik), **307 köyün** (sivil/profesyonel milis ayrımı dahil) ve **82 krallık klanının** savaş fonu verileri `.csv` olarak dışa aktarılır.
- **`AILogger`:** Yapay zekanın hangi yerleşkede, hangi kulvarda ve hangi fayda skoruyla karar aldığını zaman damgasıyla dosyaya yazar:

```text
[Yaz 1, 1084] VERGİ | Chaikand (Lord: Monchug) | Karar: Akilli Vergi Yonetimi | Puan: 50.0
[Yaz 1, 1084] POLİTİKA | Chaikand (Lord: Monchug) | Karar: Politika: Soylulardan Vergi Al | Puan: 62.6
[Yaz 1, 1084] ASKERİYE | Chaikand (Lord: Monchug) | Karar: Askeriye: Soylu Maiyeti Topla | Puan: 210.0
```

- Her iki bileşen `#if DEBUG` derleme koşuluyla izole edildiği için son kullanıcı (`Release`) derlemesinde sıfır dosya I/O veya bellek yükü oluşturur.
