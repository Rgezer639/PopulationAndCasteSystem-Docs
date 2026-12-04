# Teknik Vaka Analizleri (Bug Post-Mortems)

Bu doküman, projenin 7 aylık geliştirme sürecinde ve Nexus Mods'ta canlı yayındayken karşılaşılan gerçek mühendislik problemlerini, ilk hatalı varsayımları, kök neden analizlerini ve uygulanan kalıcı çözümleri içerir.

---

## Vaka 1: Canlı Ortam — Kuşatmada Paralı Asker Terhisi ve `MissingMethodException`

**Bağlam:** Mod yayındayken bir oyuncu, kuşatma sırasında tüccarların getirdiği paralı askerlerin (`MerchantSiegeDefenseBehavior`) garnizon limitini aştığı için oyun motoru tarafından her gün otomatik terhis edildiğini bildirdi.

**İlk Deneme ve Alınan Hata:**
- İlk yaklaşımda garnizon limitinin `DefaultSettlementGarrisonModel` içinde hesaplandığı varsayılarak bu sınıfa yama yazıldı.
- Ancak hedef metot imzası uyuşmadığı için oyun açılışında `MissingMethodException` çökmesi yaşandı.

**Kök Neden Analizi (`dnSpy`):**
- Derlenmiş `TaleWorlds.CampaignSystem.dll` kütüphanesi `dnSpy` ile incelendiğinde, Bannerlord mimarisinde garnizonların yerleşkeye bağlı pasif bir sayı değil, birer `MobileParty` nesnesi olarak temsil edildiği görüldü.
- Garnizon kapasite sınırının da `DefaultSettlementGarrisonModel` yerine `DefaultPartySizeLimitModel` (`CalculateMobilePartyMemberSizeLimit`) üzerinden hesaplandığı tespit edildi.

**Tasarım Kararı ve Çözüm:**
- **Alternatif (Reddedildi):** Paralı askerleri garnizon yerine milis havuzuna kaydırmak kolay bir geçici çözümdü ancak hem rol yapma/oyun mantığını bozuyor hem de garnizon maaş/savaş mekaniklerinden koparıyordu.
- **Uygulanan Çözüm:** `MerchantSiegeDefenseBehavior` içinde kuşatmada kiralanan asker sayısını takip eden bellek yapısı (`_addedMerchantsCount` + `GetAddedMerchantsCount`) üzerinden, yalnızca kuşatma süresince garnizon kapasitesini dinamik artıran ve kuşatma bitince eski haline döndüren Harmony Postfix yaklaşımıyla sorun çözüldü.

---

## Vaka 2: Köy Sivil Savunmacılarının Profesyonel Milisleri Silmesi (`V1.0.10` – `V1.1.1`)

**Problem:** Köylerin nüfusuna oranla silahlanan sivil halkın (`settlement.Culture.Villager`) günlük döngüde köy milis birliğine eklenmesiyle birlikte, oyun motoru milis parti kapasitesinin aşıldığını algılayıp köyün kendi eğittiği zırhlı profesyonel milisleri terhis etmeye başladı.

**Kök Neden:**
- Bannerlord'da köy milis birliği de bir `MobileParty` limitine tabidir.
- Ayrıca `MemberRoster`'a doğrudan birlik eklenip `settlement.Militia` sayacı senkronize edilmediğinde veya toplam milis üzerinden işlem yapıldığında, oyun motoru fazla gördüğü birimleri (profesyoneller dahil) günlük kontrolde siliyordu.

**Çözüm (İki Katmanlı):**
1. **Kapasite Kalkanı (`PopulationPartySizeLimitModel`):** `DefaultPartySizeLimitModel.GetPartyMemberSizeLimit` metodu override edilerek köy milis partilerinin kapasitesi, köyün savaşabilir nüfusuna oranla dinamik artırıldı.
2. **Sadece Fark (Delta) Senkronizasyonu (`PopulationBehavior`):** Profesyonel milislere hiç dokunmadan yalnızca `Villager` sayısının hedef ile farkı (`difference`) hesaplanıp hem `MemberRoster`'a hem `settlement.Militia` değerine işlendi.

```csharp
int currentPeasantsInRoster = militiaParty.MemberRoster.GetTroopCount(peasantCharacter);
int difference = targetPeasants - currentPeasantsInRoster;

if (difference != 0)
{
    militiaParty.MemberRoster.AddToCounts(peasantCharacter, difference);
    settlement.Militia += difference; // Oyun motoru sayacı ile senkronizasyon
}
```

**Sonuç:** `PopulationDataExporter` ile tüm harita `.csv` çıktısına dökülerek köylerin hem sivil savunmacıları hem profesyonel milisleri aynı anda koruduğu doğrulandı.

---

## Vaka 3: War Sails DLC Arayüz Kırılması ve Adaptör Projesi (`V1.1.0`)

**Problem:** *War Sails (`NavalDLC`)* eklentisi aktif edildiğinde Klan ekranına eklenen "Nüfus Politikaları" sekme butonu çalışmayı durdurdu.

**Kök Neden:**
- `dnSpy` incelemesinde `NavalDLC` eklentisinin Klan ekranında standart `ClanManagementVM` yerine `NavalDLC.ViewModelCollection.ClanManagement.NavalClanManagementVM` sınıfını devreye soktuğu görüldü.
- Ana moddaki `NufusPolitikaMixin` yalnızca `ClanManagementVM` sınıfını hedeflediği için DLC aktifken bağlanamıyordu.

**Mimari Ödünleşim ve Çözüm:**
- Ana projeye doğrudan `NavalDLC.dll` referansı eklemek, DLC sahibi olmayan tüm oyuncularda `FileNotFoundException` / tip yükleme çökmesine yol açacaktı.
- Bunun yerine çözüm dosyasına ikinci ve bağımsız bir proje (`NufusModu.WarSailsPatch`) eklendi. Bu modül `SubModule.xml` üzerinden `PopulationAndCasteSystem` + `NavalDLC` bağımlılıklarını şart koşarak yalnızca DLC'li kurulumlarda aktif olur ve ana moddaki `NufusPopupVM` ile `DilAsistanı` sınıflarını kod tekrarı olmadan kullanır.

---

## Vaka 4: Farklı Sistemlerde Refah Arayüzü Tooltip Çökmesi ve Kale Eksikliği (`OverlayPatch`)

**Problem:** Yerleşke üst barındaki Refah (*Prosperity*) alanına entegre edilen nüfus özeti tooltip'i geliştirme makinesinde sorunsuz çalışırken, başka bir oyuncunun bilgisayarında fareyle üzerine gelindiğinde oyunun çökmesine neden oldu. Ayrıca kalelerde refah detayı düzgün çekilemiyordu.

**Kök Neden:**
- Bannerlord'da `BasicTooltipViewModel` içine verilen lambda fonksiyonu, fare üzerine gelindiğinde (lazy evaluation) çağrılır. Farklı mod kurulumlarında veya kale/yerleşke geçiş anlarında `settlement.Town` referansının beklenen durumda olmaması ya da native `CampaignUIHelper` çağrısının beklenmeyen hata fırlatması UI katmanını doğrudan çökertebiliyordu.
- İlk sürümde yalnızca `settlement.IsTown` kontrolü yapıldığı için kalelerin (`IsCastle`) refah tooltip'i de eksik kalıyordu.

**Çözüm (`OverlayPatch.cs`):**
- Hem `IsTown` hem `IsCastle` için `settlement.Town != null` koruması eklendi.
- Native tooltip çağrısı `try-catch` bloğuyla izole edilerek üçüncü parti mod çakışmalarında dahi modun kendi nüfus raporunun çökmeden gösterilmesi sağlandı.

```csharp
__instance.ProsperityHint = new BasicTooltipViewModel(() =>
{
    List<TooltipProperty> list = new List<TooltipProperty>();
    try
    {
        if ((settlement.IsTown || settlement.IsCastle) && settlement.Town != null)
            list = CampaignUIHelper.GetTownProsperityTooltip(settlement.Town);
        else if (settlement.IsVillage && settlement.Village != null)
            list = CampaignUIHelper.GetVillageProsperityTooltip(settlement.Village);
    }
    catch { /* Üçüncü parti arayüz uyumsuzluğunda çökmeyi izole et */ }

    string rapor = stats.GetPopulationDetails(settlement, model);
    MetniListeyeEkle(list, rapor);
    return list;
});
```

---

## Vaka 5: Az Nüfuslu Sınıflarda Küsurat Kaybı (`FractionPool`) (`V1.0.11`)

**Problem:** Soylular gibi nüfusu küçük sınıfların günlük nüfus artışı `+0.15` ile `+0.40` arasında kalıyordu. Her gün doğrudan tam sayıya (`int`) dönüştürüldüğü için bu değerler sıfırlanıyor ve soylu sınıfı zaman içinde hiç büyüyemiyordu.

**Çözüm:**
- `PopulationStats` sınıfına her bir sınıf için `SaveableField` ile korunan 6 adet `float` küsurat havuzu (`NobleFractionPool`, `MerchantFractionPool` vb.) eklendi.
- Günlük hesaplanan ondalık değişim havuza eklenir; havuz `+1` veya `-1` tam eşiğine ulaştığında yalnızca tam kısım nüfusa aktarılır ve artan küsurat sonraki güne taşınır.

---

## Vaka 6: Simülasyon Durum (State) ve Olay Zamanlaması Hataları

Geliştirme ve test süreçlerinde yakalanıp düzeltilen kritik mantık ve veri tutarlılığı hataları:

1. **Nüfusun 4'e Katlanması Bug'ı (`V1.0.10`):** `V1.0.7` sürümünde veri modeli *hane sayısından* doğrudan *kişi sayısına* geçirildikten sonra, kuşatma/yağma sonrası nüfus eksiltme bloğunda kalan eski `haneOrtalaması (4)` çarpanı yüzünden kalan nüfus ekranda 4 katına fırlıyordu (ör. 700 → 2800). Kalan nüfus doğrudan sınıf toplamlarına eşitlenerek hata giderildi.
2. **AI Kapsam (Scope) Hatası (`V1.0.11`):** `PopulationBehavior.OnDailyTickSettlement` içindeki blok kapsamı nedeniyle Utility AI karar motoru yalnızca köylerde tetikleniyordu. Kapsam düzeltilerek şehir, kale ve köylerin tamamı günlük karar döngüsüne bağlandı.
3. **Yağma Event Zamanlaması ve Hayalet Vergi (`V1.0.10`):** Yağma nüfus kaybı `VillageBeingRaided` (yağma başladı) yerine `VillageLooted` (yağma tamamlandı) olayına taşındı; böylece yağmayı yarıda bırakıp kaçan lordların köy nüfusunu haksız silmesi önlendi. Ayrıca yağmalanmış köylerde arayüzün gelir göstermesi engellendi.
4. **Şehir Düştüğünde Yanlış Terhis Koruması (`V1.0.7`):** Kuşatma savunmasında eklenen zanaatkâr/paralı askerlerin kuşatma bitiminde terhis edilmesi sırasında, şehir düşüp el değiştirmişse yeni sahibin garnizon/milisinden yanlışlıkla asker silinmesini engellemek için kuşatma başında `_originalOwners` sözlüğü kaydedildi; sahip değiştiyse terhis işlemi erken kesiliyor.
5. **Üçüncü Parti Kültür Fallback Zinciri:** `MerchantSiegeDefenseBehavior` içinde kültür modlarında `Guard` veya `CaravanGuard` eksik olabileceğinden `BasicMercenaryTroops → EliteMilitiaTroop`, `GarrisonParty` yoksa `MilitiaPartyComponent` şeklinde çok kademeli geri dönüş zinciri kuruldu.
