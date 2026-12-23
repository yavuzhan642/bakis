# Bakis

Ray-Ban Meta gözlükle bir dükkâna, restorana ya da tarihi bir yapıya bakıp gözlüğün tuşuna basınca orasının ne olduğunu Türkçe sesli söyleyen iOS uygulaması: adı, türü, şu an açık mı ve (Google ile) puanı. Sonra telefona dokunmadan sohbet edilebilir: tarihi bir yapıda "Ne zaman yapılmış?", bir restoranda "Dürümü nasıl?". Tabelası olmayan şeyler de sorulabilir: bir camide tek bir çiniye bakıp "Bu ne?" demek için telefonu çıkarıp fotoğraf çekmek gerekmez. Telefon cepte kalır; görüntü gözlüğün kamerasından gelir, cevap gözlüğün hoparlöründen duyulur.

Kişisel bir prototip; mimarisi ve kodu bana ait. App Store'a çıkmayacak. iPhone, iOS 17.2 ve üstü · Meta Wearables Device Access Toolkit (DAT) iOS SDK 1.1.1

## Ne yapıyor

### Tabelayı okur
Gözlüğün kamerasından gelen kare Apple Vision ile okunur: Türkçe, İngilizce, Fransızca, İspanyolca ve İtalyanca. Okunan satırlar arasından dükkânın adı olabilecekler seçilir; fiyatlar, telefon numaraları, "AÇIK" yazıları, Coca-Cola gibi tek başına marka yazıları ve kapı notları elenir. Her satırın neden seçildiği ya da elendiği ekranda görünür.

### Önce konum, sonra tabela
Kullanıcı zaten mekânın önünde durduğu için en güçlü kanıt konumdur. Çevredeki yerler OpenStreetMap'ten alınır: 50–100 m içindeki dükkânlar ve 500 m içindeki ünlü yapılar. Tabeladaki ad bu kısa listeden birini seçer. Ad okunamazsa tabeladaki tür kelimesi (BURGER, ECZANE, CAMİİ, BOULANGERIE, TRATTORIA, MUSEO) bakar; o da yoksa çevredeki en belirgin ünlü yapı önerilir.

### Baktığın yön
Tabela yoksa baktığın yönün ±20° içindeki yerlere bakılır. Yön önce gözlüğün kendi hareket sensörlerinden (DAT Motion) alınır; gözlük veri göndermiyorsa telefonun pusulasına dönülür.

### Google ile tamamlama (isteğe bağlı)
Tabeladaki ad Google Places'te aranır; adı tabelaya uymayan sonuç kullanılmaz. Google; puanı, yorum sayısını, açılış saatlerini ve yorumları ekler. Ünlü yapılarda puan sesli okunmaz, sadece yemek yerleri ve gündelik mekânlarda okunur.

### Sesli cevap ve kart
Cevap Türkçe bir cümle olarak okunur: "Bu Ayasofya. Cami. Şu an açık, kapanış saati on dokuz buçuk." ya da tabelasız bakışta "Yakınındaki en önemli yer: Eyfel Kulesi, yaklaşık 90 metre ötede." Telefonda da bir kart açılır: yer, tür, mesafe, açık mı, cevabın neye dayandığı ve diğer olasılıklar. Emin olmadığında "emin değilim" der.

### Tabelası olmayan şeyler (isteğe bağlı)
Selimiye Camii'nin içinde ters laleye bakarken konum yalnızca hangi camide olunduğunu söyler. Tabela cevabı vermediğinde taranan kare, bulunan yerin OpenStreetMap bilgisi ve Wikipedia makalesiyle birlikte Gemini'ye gider; cevap bakılan şeyin adı ve birkaç cümlelik hikâyesidir. Modelden rivayeti rivayet diye anlatması, emin değilse söylemesi, kitabe ve menüleri Türkçe okuması, kişileri tanımlamaması istenir. 20 saniyede cevap gelmezse konumdan bulunan cevap verilir. Tabelası okunan dükkân ve restoranlarda kare yalnızca soru gerektirirse ("Şu yazı ne?") gönderilir. Özellik ayarlardan kapatılabilir.

### Yer hakkında sohbet (isteğe bağlı)
Uygulama yeri söyledikten sonra kısa bir ses çalıp dinlemeye geçer; soruyu cevaplar ve yeniden dinler. "Tamam" denince ya da susulunca sohbet biter, "Bu ne?" yeni bir tarama başlatır, gözlüğün tuşu konuşmayı keser. Uygulama sorulmadan konuşmaz. Soru karttan da sorulabilir ya da yazılabilir. İki tür soru var:

- **Tarihi yerler:** "Burası neden ünlü?", "Ne zaman yapılmış?" gibi sorulara Gemini kısa, konuşur gibi Türkçe cevap verir. Cevap yerin OpenStreetMap bilgisine ve Wikipedia makalesine dayanır; makale adla değil Wikidata kimliğiyle bulunur (Türkçe Wikipedia'da "Aşk Çeşmesi" bir müzik albümüdür), önce Türkçesi alınır, kaynağı ekranda yazar.
- **Yemek yerleri:** "Lahmacunu nasıl?" sorusunda yapay zekâ yalnızca konuyu ve aranacak kelimeleri belirler. Uygulama Google yorumlarında o kelimenin geçtiği cümleyi telefonda bulur ve yazarıyla birlikte olduğu gibi okur: "Ahmet Y. 5 yıldız vermiş ve şöyle yazmış: …". Hiçbir yorumda geçmiyorsa bunu söyler. Puanı da uygulama okur.

Google'ın şartları yorumları başka bir yapay zekâya vermeyi yasakladığı için yorumlar, yazarlar ve puan modele hiç gönderilmez; bunu bir test kontrol eder. Koordinatlar da gönderilmez; yerin adı ve açık bilgileri gider. Kamera karesi yalnızca yukarıdaki iki durumda gider. Uygulama kareyi ve sohbeti saklamaz. Gemini API'nin ücretsiz katmanı kullanılır, yani maliyeti sıfırdır; bu katmanda Google gönderilen içeriği hizmetini geliştirmek için kullanabilir.

### Doğal ses
Gemini anahtarı varsa cevapları Gemini'nin ses modeli okur; ayarlarda sekiz ses var. Google puanı, yorumları ve saatleri modele verilemeyeceği için bunları telefonun kendi sesi okur; ağ yoksa ya da ses 8 saniyede gelmezse de o devreye girer. Sayılar okunmadan önce yazıya çevrilir: "1610" → "bin altı yüz on", "II. Selim" → "ikinci Selim".

### Ölçüm
Her tarama cihazda kaydedilir; kullanıcı kartta "doğru" ya da "yanlış" der. Denemeler ekranı hangi yöntemin (tabela + OSM, tabela + Google, tür, konum, yön) ne kadar tuttuğunu ve ne kadar sürdüğünü gösterir; kayıtlar CSV ve JSON olarak dışa aktarılır. Yöntemler ayarlardan tek tek kapatılıp karşılaştırılabilir. "Yanlış" denince doğrusu da seçilebilir.

Mac'te çalışan ayrı bir araç iki şey yapar: dışa aktarılan denemeleri güncel kodla yeniden cevaplar ve haritadaki 80 gerçek yer için tabela çizip (farklı yazı tipleri, eğim, bulanıklık, karanlık) tanıma hattını sınar. İlk çalıştırmada bulunan beş hata düzeltildi; 480 çizilmiş tabelada yanlış yeri kesinmiş gibi söyleme sayısı 19'dan 8'e indi. Bunlar sokak sonucu değil, kodun iki sürümünü karşılaştırmak için.

## Nasıl çalışıyor

```
Kare ─▶ Metin okuma ─▶ Tabela adayları ─▶ Yer bulma ─────────────▶ Cevap ─▶ Ses + kart
(gözlük    (Vision)      (eleme, ilk 3)    ├ OpenStreetMap (konum önce)  (Türkçe)
 ya da                                     ├ Google Places (isteğe bağlı, ad doğrulamalı)
 telefon)                                  └ yön konisi ±20° (tabela yoksa)
                                      Deneme kaydı (JSONL / CSV) ◀── her tarama + doğru/yanlış

Soru (ses ya da yazı) ─▶ Gemini ◀── OSM etiketleri + Wikipedia
                           ├ "yorumları oku" / "puanı oku" ─▶ uygulama Google yorumlarını telefonda bulur, yazarıyla okur
                           └ "resme bak" ─▶ taranan kare gönderilir

Tabela cevabı vermezse: kare + yer bilgisi ─▶ Gemini ─▶ bakılan şeyin adı ve hikâyesi
```

## Teknik

Swift 6 ve SwiftUI. Meta'nın DAT SDK'sı dışında üçüncü parti kütüphane yok.

| Konu | Nasıl |
| --- | --- |
| Gözlük | Meta DAT SDK: tek bir `DeviceSession` üzerinden kamera akışı, gözlük tuşu (Inputs) ve hareket sensörleri (Motion). Gözlük olmadan `MockDeviceKit` ile aynı kod yolu çalışır. |
| Kamera kaynağı | Tek bir `CameraSource` protokolü, iki uygulaması: gözlük (DAT `Stream`) ve iPhone kamerası (`AVCaptureSession`). Kaynak yalnızca en yeni kareyi tutar; OCR kendi hızında örnekler, yavaş bir okuma kuyruk biriktirmez. |
| Metin okuma | Apple Vision, `tr-TR`, `en-US`, `fr-FR`, `es-ES`, `it-IT` (Türkçe önce), bir actor içinde, ana thread dışında. |
| Tabela adayları | Kurallı bir eleme, ardından `0.55·boyut + 0.20·konum + 0.15·güven + 0.10·biçim` puanı. Kelime listeleri (kapı yazıları, saatler, markalar, tür kelimeleri) dil dil ayrı sözlüklerde; yeni bir dil eklemek mantığa dokunmaz. |
| Yer verisi | OpenStreetMap Overpass API. Üç sunucu sırayla denenir; hata sayfaları ve haftalarca eski veriler ayıklanır, sunucu çökünce artan aralıklarla tekrar denenir. Çevrenin anlık görüntüsü önbellekte tutulur; eşleştirme her karede ağa gitmeden çalışır. |
| Ad benzerliği | Türkçe harf katlamalı (ı/İ, ğ, ş) Levenshtein ve kelime eşleştirmesi. Yerin tüm adlarına bakılır (`name:tr`, `name:en`, `alt_name`, `brand`…), iki satıra bölünmüş tabela adları birleştirilerek de denenir. Berabere kalan ünlü yerlerde adın kaç dilde kayıtlı olduğu belirler. |
| Açık mı | OSM'nin `opening_hours` etiketi uygulamada çözümlenir: gün aralıkları, gece yarısını geçen saatler, `24/7`, istisnalar. |
| Google Places | Places API (New) Text Search, tarama başına en fazla iki istek. Önbelleksiz, çerezsiz oturum; cihazda yalnızca `place_id` saklanır, Google atfı ve yorum yazarları her zaman gösterilir. |
| Yön | Gözlüğün ivmeölçer ve manyetometresinden eğim düzeltmeli pusula ya da yönelim kuaterniyonu; 1 saniyelik dairesel ortalama ve sapmasıyla güven. Gözlüğün eksenleri SDK'da belgelenmediği için ayar olarak tutulur. |
| Yapay zekâ sohbeti | Gemini API (`gemini-3.8-flash`, ücretsiz katman), SDK'sız doğrudan HTTP. Düşünme seviyesi düşük (kısa cevap, hızlı). Function calling: model `quote_reviews`, `read_rating` ve `look_at_picture` fonksiyonlarını çağırır, uygulama çalıştırır; geçmişte çağrının yerine "uygulama şunu okudu" notu kalır. Sağlayıcı tek bir protokolün arkasında; ilk sürüm Claude API ile yazıldı, sohbet mantığı aynı kalarak Gemini'ye taşındı. |
| Görüntü | Taranan kare en fazla 1280 piksellik, üst verisiz JPEG olarak gider ve yalnızca bellekte tutulur. Sonraki sorular aynı kareyi kullanır. |
| Wikipedia | Wikidata kimliğinden makale adı, MediaWiki API'den düz metin; Türkçe makale kısaysa İngilizcesi eklenir, makale başına en fazla 10.000 karakter. CC BY-SA atfı ekranda. |
| Sesli soru | `SFSpeechRecognizer` (`tr-TR`), telefon destekliyorsa cihazda; ses dışarı çıkmaz. Ses oturumu Bluetooth eller serbest girişe açık, böylece gözlüğün mikrofonu kullanılabilir. Dinlerken gözlüğün kamera akışı durdurulur, sonra aynı oturumda yeniden açılır. |
| Ses | Gemini TTS (`gemini-3.8-flash-tts`), yedeği `AVSpeechSynthesizer`. Gözlüğün hoparlörü sıradan bir Bluetooth ses çıkışı; cevap telefonun sesi nereye gidiyorsa orada çalar. |
| Deneme kaydı | Yalnızca eklenen JSON Lines dosyası; okunamayan satırlar atlanır, sonradan gelen "doğru/yanlış" satırı öncekini ezer. OCR satırları ve o anki OpenStreetMap yerleri de tutulur ki deneme yeniden çalıştırılabilsin; Google verisi tutulmaz. CSV dışa aktarımı. |
| Arayüz | SwiftUI, iOS 26'da Liquid Glass. Grafit tema: renk yalnızca anlam taşıyan yerlerde (açık/kapalı, emin değilim, OCR kutuları). |

## Mimari

Tek bir kurala göre iki katman: **cihaza dokunan her şey uygulamada, yalnızca düşünen her şey pakette.** Ölçüm aracı aynı paketi kullanır.

| Katman | İçinde | Nasıl test ediliyor |
| --- | --- | --- |
| `Bakis` (iOS uygulaması) | DAT SDK, kamera, konum, ses, SwiftUI ekranları, ayarlar | Simülatör + MockDeviceKit, cihaz |
| `GuideKit` (Swift paketi) | OCR sonrası her şey: tabela seçimi, yer eşleştirme, cevap metni, açılış saatleri, Google kontrolü, yön hesabı, kayıt, sohbet, sesli komutlar, sayıların okunuşu, Gemini ve Wikipedia istemcileri | Mac'te `swift test` |
| `bakis-eval` (Mac aracı) | Denemeleri yeniden çalıştırma, çizilmiş tabelalarla ölçüm | GuideKit'i olduğu gibi kullanır |

Eşleştirme, cevap metni ve istatistikler saf fonksiyonlar: aynı girdi her zaman aynı kararı ve aynı gerekçeyi verir. Bu yüzden ekranda "neden bu cevap" her zaman yazılı.

## Test

- GuideKit'te 225 birim testi: her eleme kuralı (Fransızca, İspanyolca ve İtalyanca tabelalar dahil; Roma, Madrid ve Paris'ten gerçek kayıtlarla), ad benzerliği, her karar dalı, açılış saatleri, Google sonuçlarının yorumu, yön hesabı (24 eksen ve 3 koordinat çerçevesi), kayıt ve CSV, sohbet (yorum alıntılama, Wikipedia, Gemini istek/cevap biçimi, modele hiçbir Google verisinin gitmediği), görüntüyle sorma, sesli komutlar, sayı ve tarihlerin okunuşu, denemelerin yeniden çalıştırılması.
- Gerçek Overpass cevaplarından kaydedilmiş yerler test verisi olarak kullanılıyor: İzmir Bornova, Sultanahmet, Eyfel Kulesi, Sagrada Família.
- Google test verileri tamamen uydurma; gerçek Google cevabı repoya girmez.
- Simülatörde gerçek ağ yerine kayıtlı cevapları sunan küçük bir yerel sunucu (Overpass, Google ve Gemini yerine) ve örnek tabela videolarıyla uçtan uca deneme.

## Sayılarla

- Yaklaşık 15.800 satır Swift: uygulama 5.800, GuideKit 6.300, testler 3.300, ölçüm aracı 400
- 11 aşamada geliştirildi: gözlük ve canlı OCR, tabela seçimi, OpenStreetMap eşleştirmesi, sesli cevap, Google Places, yön konisi, ölçüm ekranı, yapay zekâ sohbeti, eller serbest sohbet, doğruluk ölçüm aracı, görüntüden tanıma ve doğal ses
- İlk commit 15 Aralık 2026

## Durum

Simülatörde ve sanal gözlükle (MockDeviceKit) uçtan uca çalışıyor; iPhone'da telefon kamerasıyla deneniyor. Gerçek gözlükle deneme henüz yapılmadı: gözlüğün yön sensörlerinin eksenleri ve mikrofonu gerçek cihazda doğrulanacak. Sohbet, görüntüden tanıma ve doğal ses simülatörde, hazır cevaplar veren yerel bir sunucuyla denendi; gerçek Gemini'ye henüz bağlanmadı. Eller serbest sohbette sorular simülatöre yazıyla verildi; gerçek konuşmayla ve cepte kullanım denenmedi.

## Kaynak kodu

Kaynak kodu private bir repoda. Görmek isteyenlere erişim verebilirim.
