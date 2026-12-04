# Teknik Vaka Analizleri (Bug Post-Mortems)

Bu doküman, projenin geliştirme, test (9 kontrollü test turu · 49 zaman serisi `.csv` raporu) ve Nexus Mods canlı yayın süreçlerinde tespit edilip çözülen gerçek mühendislik problemlerini içerir.

---

## Vaka 1: Veri Odaklı Dengeleme — Aşırı Kalabalıkta Sınıfsal Çöküş ve Hayalet Vergi (`V1.0.10`)

**Problem (Test Raporlarıyla Tespiti):**
- **Sınıfsal Çöküş:** İlk aşırı kalabalık formülünde kapasite aşıldığında en yüksek cezanın Avam sınıfına uygulanması hedeflenmişti. Yapılan oyun içi test ölçümlerinde (`Mod Test sonuçları`, Ağustos 2026) tek bir şehirde Avam günde `-300` erirken Zanaatkâr `+90`, Tüccar `+114`, Soylu `+14` büyümeye devam etti *(mevcut nüfuslar: 10.500 / 8.600 / 2.800 / 500)*. Bu durum uzun vadede alt tabakayı tamamen yok eden bir mantık hatası oluşturuyordu.
- **Hayalet Vergi:** Bir sınıfın nüfusu sıfıra indiğinde dahi cüzdandaki refah payı (`WealthShare`) kaldığı için o sınıf vergi üretmeye devam ediyordu.

**Kök Neden:**
- Kapasite aşımında sınıf bazlı asimetrik ceza, büyüme çarpanlarını dengeleyemiyordu.
- Vergi formülü yalnızca refah payına bağlıydı; mevcut sınıf nüfusunu bir sönümleme/doygunluk çarpanı olarak hesaba katmıyordu.

**Çözüm:**
1. Aşırı kalabalık cezası (`DefaultPopulationModel.GetOvercrowdingEffectForClass`) tüm sınıflara kendi nüfuslarıyla orantılı ve büyüme hızını kesin olarak frenleyecek şekilde (`overcapacityRatio * 0.15f`) yeniden yazıldı; kapasiteye yaklaşırken büyümeyi yumuşatan boşluk çarpanı eklendi.
2. `PopulationTaxModel.GetBaseTaxForClass` içine erken çıkış (`if (currentPop <= 0) return 0f;`) ve dinamik doygunluk katsayısı (`currentPop / (currentPop + doygunlukSabiti)`) eklendi.

---

## Vaka 2: Köy Sivil Savunmacılarının Profesyonel Milisleri Silmesi (`V1.0.10` – `V1.1.1`)

**Problem:** Köylere nüfuslarının belirli bir oranında sivil savunmacı (`settlement.Culture.Villager`) eklendiğinde, oyun motoru milis parti limitinin aşıldığını algılayıp köyün kendi eğittiği zırhlı profesyonel milisleri terhis etmeye başladı.

**Kök Neden:**
- Bannerlord'da köy milis birliği de bir `MobileParty` kapasite sınırına tabidir.
- Ayrıca `MemberRoster`'a doğrudan birlik eklenip `settlement.Militia` sayacı senkronize edilmediğinde, motor fazla gördüğü birimleri (profesyoneller dahil) günlük kontrolde siliyordu.

**Çözüm (İki Katmanlı):**
1. **Kapasite Kalkanı (`PopulationPartySizeLimitModel`):** `DefaultPartySizeLimitModel.GetPartyMemberSizeLimit` metodu override edilerek köy milis partilerinin kapasitesi savaşabilir nüfusa göre dinamik artırıldı.
2. **Sadece Fark (Delta) Senkronizasyonu (`PopulationBehavior`):** Profesyonel milislere dokunmadan yalnızca `Villager` hedef farkı (`difference`) hesaplanıp hem `MemberRoster`'a hem `settlement.Militia` değerine işlendi.

```csharp
int currentPeasantsInRoster = militiaParty.MemberRoster.GetTroopCount(peasantCharacter);
int difference = targetPeasants - currentPeasantsInRoster;

if (difference != 0)
{
    militiaParty.MemberRoster.AddToCounts(peasantCharacter, difference);
    settlement.Militia += difference; // Oyun motoru sayacı ile senkronizasyon
}
```

**Veri ile Doğrulama (`Test 7` & `Test 9`):** `PopulationDataExporter` ile **307 köyün** 91 oyun günü boyunca (`Gün 91142 → 91233`) `.csv` çıktısı alındı; yerleşkelerin hem sivil hem profesyonel milisleri aynı anda koruduğu doğrulandı *(ör. `Alantas`: 215 sivil + 112 profesyonel; `Talivel`: 279 sivil + 185 profesyonel)*.

---

## Vaka 3: War Sails DLC Arayüz Kırılması ve Adaptör Projesi (`V1.1.0`)

**Problem:** *War Sails (`NavalDLC`)* eklentisi aktif edildiğinde Klan ekranına eklenen "Nüfus Politikaları" sekme butonu çalışmayı durdurdu.

**Kök Neden:**
- `dnSpy` incelemesinde `NavalDLC` eklentisinin Klan ekranında standart `ClanManagementVM` yerine `NavalDLC.ViewModelCollection.ClanManagement.NavalClanManagementVM` sınıfını kullandığı tespit edildi.
- Ana moddaki `NufusPolitikaMixin` yalnızca `ClanManagementVM` sınıfını hedeflediği için DLC aktifken bağlanamıyordu.

**Mimari Ödünleşim ve Çözüm:**
- Ana projeye doğrudan `NavalDLC.dll` referansı eklemek, DLC sahibi olmayan oyuncularda açılış çökmesine yol açacaktı.
- Bunun yerine çözüm dosyasına bağımsız bir adaptör projesi (`NufusModu.WarSailsPatch`) eklendi. `SubModule.xml` üzerinden yalnızca hem `PopulationAndCasteSystem` hem `NavalDLC` aktifse yüklenir ve ana moddaki `NufusPopupVM` ile `DilAsistanı` sınıflarını kod tekrarı olmadan yeniden kullanır.

---

## Vaka 4: Farklı Sistemlerde Refah Arayüzü Tooltip Çökmesi ve Kale Eksikliği (`OverlayPatch`)

**Problem:** Yerleşke üst barındaki Refah (*Prosperity*) alanına entegre edilen nüfus özeti tooltip'i geliştirme makinesinde sorunsuz çalışırken, başka bir bilgisayarda fareyle üzerine gelindiğinde çökme yaşandı. Ayrıca kalelerin refah detayı eksik kalıyordu.

**Kök Neden:**
- Bannerlord'da `BasicTooltipViewModel` içine verilen lambda fonksiyonu fare üzerine gelindiğinde çağrılır. Farklı ortam/mod kombinasyonlarında `settlement.Town` referansı veya native `CampaignUIHelper` çağrısı beklenmeyen hata fırlattığında UI katmanı çöküyordu.
- İlk sürümde yalnızca `settlement.IsTown` kontrol edildiği için kaleler (`IsCastle`) kapsam dışı kalmıştı.

**Çözüm (`OverlayPatch.cs`):**
- `IsTown || IsCastle` kontrolü ve `settlement.Town != null` koruması eklendi.
- Native tooltip çağrısı `try-catch` bloğuyla izole edilerek uyumsuzluk durumunda dahi modun kendi nüfus raporunun çökmeden gösterilmesi sağlandı.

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

**Problem:** Soylular gibi nüfusu küçük sınıfların günlük nüfus artışı `+0.15` ile `+0.40` aralığında kalıyordu. Doğrudan `int` dönüşümü yapıldığında bu artışlar her gün sıfırlanıyor ve soylu sınıfı zaman içinde büyüyemiyordu.

**Çözüm:**
- `PopulationStats` sınıfına her sınıf için `SaveableField` ile kaydedilen 6 adet `float` küsurat havuzu (`NobleFractionPool` vb.) eklendi.
- Günlük ondalık artış havuza eklenir; havuz tam sayı eşiğine (`>= 1` veya `<= -1`) ulaştığında yalnızca tam kısım nüfusa aktarılır ve artan küsurat sonraki güne taşınır.

---

## Vaka 6: Simülasyon Durum (State) ve Olay Zamanlaması Hataları

1. **Nüfusun 4'e Katlanması Bug'ı (`V1.0.10`):** `V1.0.7`'de veri modeli *hane sayısından* doğrudan *kişi sayısına* geçirildikten sonra, kuşatma/yağma sonrası nüfus eksiltme bloğunda kalan eski `haneOrtalaması (4)` çarpanı yüzünden kalan nüfus ekranda 4 katına fırlıyordu (ör. 700 → 2800). Toplam nüfus doğrudan güncel sınıf toplamlarına eşitlenerek hata giderildi.
2. **AI Kapsam (Scope) Hatası (`V1.0.11`):** `PopulationBehavior.OnDailyTickSettlement` içindeki blok kapsamı nedeniyle Utility AI karar motoru yalnızca köylerde tetikleniyordu. Kapsam düzeltilerek şehir, kale ve köylerin tamamı günlük karar döngüsüne bağlandı.
3. **Yağma Event Zamanlaması, Travma ve Hayalet Vergi (`V1.0.10`):** Yağma kaybı `VillageBeingRaided` yerine `VillageLooted` olayına taşındı; yağmalanan köylerde mutluluğun `92` seviyesinde kalması çelişkisi savaş/yağma travmasıyla giderildi ve yağmalanan köylerde arayüzün gelir göstermesi kapatıldı.
4. **Şehir Düştüğünde Yanlış Terhis Koruması (`V1.0.7`):** Kuşatma savunmasında eklenen zanaatkâr/paralı askerlerin kuşatma bitiminde terhis edilmesi sırasında şehir el değiştirmişse yeni sahibin birliklerinden yanlışlıkla asker silinmesini önlemek için `_originalOwners` kontrolü eklendi.
5. **Üçüncü Parti Kültür Fallback Zinciri:** `MerchantSiegeDefenseBehavior` içinde kültür modlarında `Guard`/`CaravanGuard` eksik olabileceğinden `BasicMercenaryTroops → EliteMilitiaTroop`, `GarrisonParty` yoksa `MilitiaPartyComponent` şeklinde geri dönüş zinciri kuruldu.

---

## Bilinen Açık Sorunlar ve Planlanan İyileştirmeler (Known Issues)

Canlı topluluk bildirimleri ve iç testlerden tespit edilen, ancak büyük oyun güncellemeleri nedeniyle sonraki sürüm için sıraya alınmış açık teknik borçlar:

1. **Kuşatma Paralı Asker Garnizon Kapasitesi (Topluluk Bildirimi):** `MerchantSiegeDefenseBehavior` ile kuşatmada garnizona eklenen paralı askerlerin mevcut garnizon kapasitesini aşması durumunda oyun motoru tarafından terhis edilme riski raporlanmıştır. `dnSpy` incelemesiyle garnizon limitinin `DefaultPartySizeLimitModel` üzerinden yönetildiği doğrulanmış ve `GetAddedMerchantsCount` hazırlığı eklenmiştir; dinamik kapasite yaması sonraki sürümde tamamlanacaktır.
2. **Oturum Değişiminde `static` Veri Temizliği:** Oyunu kapatmadan ana menüye dönülüp sıfırdan yeni bir sefer başlatıldığında `PopulationBehavior.PopulationData` statik sözlüğündeki eski referansların temizlenmemesi nedeniyle ilk başlatma (`InitializeData`) tetiklenmemektedir. Sonraki sürümde oturum sıfırlama temizliği eklenecektir.
