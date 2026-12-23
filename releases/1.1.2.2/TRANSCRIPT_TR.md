# 1.1.2.2 — Özel test: MiniCPM5 1B · Türkçe transkript

Seslendirme sırasıyla metin. 89 satır. Bu metin, İngilizce seslendirme metninin Türkçe çevirisidir.

[PARAGRAPH:kanca]
MiniCPM5 çok küçük bir model, ama denetim yazılımımızla temiz faturaları neredeyse hatasız okuyor.
200 faturanın 195'ini tamamen doğru çıkardı.
Sonra aynı küçük modele daha önce hiç görmediği 300 gerçek tarama verdik.
Tek başına 23'ünü bildi.
Biz de çevresine yardım kurduk: denetim yazılımı ve sayfayı metne çeviren birkaç araç.
Sonuç 107'ye çıktı.
Modelin kendisi hiç değişmedi.
Zor yığında farkı yaratan neydi?

[PARAGRAPH:sonuc_temiz]
Kolay yığınla başlayalım: dijital metin olarak gelen temiz e-faturalar.
Tamamen doğru demek, dört bilginin de tutması demek: numara, tarih, toplam ve satıcı.
Model bunu tek başına 200 faturanın 186'sında başardı.
Yazılımımız birkaç hatayı daha yakaladı ve sayıyı 195'e çıkardı.
Burada iş görür, yeter ki ara ara kontrol edin.
[PARAGRAPH:sonuc_gercek]
Gerçek taramalarda durum başka.
En iyi yöntemimiz 300 faturanın 107'sini tamamen doğru çıkardı.
Bu, yaklaşık yüzde 36 demek.
Kalan 193 faturada en az bir bilgi yanlıştı.
Yani taramalarda onu taslak dolduran bir yardımcı gibi kullanın.
Her faturayı siz kontrol edin.
[PARAGRAPH:sonuc_kopru]
Buradan iki ders çıkıyor.
Küçük bir modeli ilk cevabıyla yargılamayın ve onu taramalarla yalnız bırakmayın.
Peki aynı model neden bir yığında bu kadar iyi, ötekinde bu kadar zorlanıyor?

[PARAGRAPH:neden_metin]
Model sayfayı hiç görmez; eline yalnız metin geçer.
Temiz e-faturada bu metin zaten kusursuzdur.
Taramada ise önce başka bir aracın görüntüyü okuması gerekir ve onun hataları modele geçer.
Yine de bozuk harfler işin yalnız bir parçası.
Kendi ürettiğimiz faturalara yapay tarayıcı hasarı eklediğimizde, yazılımımızla model yine 200'de 191'e ulaştı.
Gerçek sayfalar daha zor: yerleşim kalabalık, metnin sırası karışık.
[PARAGRAPH:neden_alan]
Peki hangi bilgi yanlış çıkıyor?
Taramaları hazır metinle, yani taranmış arşivle birlikte gelen metinle kontrol ettik.
Tarih işin kolay kısmıydı: model 289 tarihin 247'sini bildi.
Zayıf nokta satıcıydı: 221 satıcının yalnız 77'si doğruydu.
Bir sayfada çoğu zaman birkaç şirket adı geçer ve modelin birini seçmesi gerekir.
Alıştırma faturalarındaki bir ilk bulguya göre doğru ad çoğunlukla verdiğimiz listedeydi, ama model başkasını seçti.
Yani tek bir şeyi kontrol edecekseniz, satıcı adını kontrol edin.

[PARAGRAPH:adim_yazilim]
İlk adım yazılımımızdı.
Metinde bulduğu olası tarihleri, tutarları ve adları listeler.
Model bu listeden seçer, yazılım da seçimi metinle karşılaştırır.
Bu, sonucu 23'ten 70'e çıkardı.
İkisi de tek başına yetmiyor.
Daha önceki bir mühürlü sınavda, modelsiz yazılım 300 faturanın yalnız birini bildi.
[PARAGRAPH:adim_okuyucu]
İkinci adım daha iyi bir okuyucuydu, yani sayfa görüntüsünü metne çeviren araç.
Alıştırma faturalarında 12 okuma denedik ve en iyisini tuttuk.
Bu okuyucu sayfaya üç kat büyütülmüş hâliyle bakıyor.
Onunla sonuç 70'ten 89'a çıktı.
Daha iyi bir okuyucu iyi bir ilk adımdır, ama yine de yetmez.
[PARAGRAPH:adim_oylama]
Üçüncü adım, baştaki sorumuzun cevabı.
Tek bir kusursuz okuyucu aramayı bıraktık ve aynı sayfanın dokuz ayrı okumasını kullandık.
Model her okuma için bir kez cevap verir; her bilgide çoğunluk kazanır.
107'ye böyle ulaştık.
Hazır metne göre 45 faturayı düzeltti, 8'ini bozdu.
Farklı okuyucular farklı hatalar yapar; bu yüzden uzlaşmaları tek bir iyi okuyucudan daha değerlidir.
Bedeli, dokuz kat iş.

[PARAGRAPH:sinir_plato]
Fikir eklemeyi, işe yaramaz olana kadar sürdürdük; bu kez 261 alıştırma faturasında.
Orada dokuz okumalı oylama 106 aldı.
On bir okumayla sonuç 99'a düştü.
Satıcı adları için özel yazılım işe yaramadı; okumaların anlaşamadığı bilgileri modele yeniden sormak da.
Gerçek bir kazanç yoktu, durduk.
[PARAGRAPH:sinir_tavan]
Sonra daha zor bir soru sorduk: okuma kusursuz olsaydı ne olurdu?
Modele insanların düzelttiği metni verdik ve 300 faturanın 97'sini bildi.
Dokuz okumalı oylamamız, o tek kusursuz okumadan daha iyi sonuç verdi.
Bize göre model kusursuz metinde bile arada bir kayıyor, oylama da bu kaymaları örtüyor.
Üstümüzde hâlâ yer var.
195 faturada her doğru bilgi, cevapların bir yerinde geçiyordu.
Kusursuz bir seçici oraya ulaşabilirdi.
Bu yöntemlerle buraya kadar geldik.
Sıradaki kaldıraç ince ayar; onu henüz denemedik.

[PARAGRAPH:nerede_evet]
Peki biz bunu nerede kullanırdık?
Her tedarikçinin şablonu farklı olsa bile dijital faturalar uygun bir iş.
Birçok farklı şablonda model tek başına 135 faturanın 129'unu bildi.
Temiz faturanın tamamını, her kalem satırıyla birlikte de istedik.
Yazılımımızla 200 faturanın 180'i tamamen doğru geldi; kontrolle birlikte işe yarar.
[PARAGRAPH:nerede_hayir]
Hiçbir taramada tek başına çalışmasına izin vermeyin.
Fazladan tarih ve tutarların doğrularla yarıştığı kalabalık sayfalarda da dikkatli olun.
Ürettiğimiz en zor sayfalarda, yazılımla bile 200'de 149'a ulaştı.
Uzun yayıncı faturalarından oluşan küçük bir örnekte ise yedi faturanın hiçbirini bilemedi.
[PARAGRAPH:nasil_basla]
Bunu işinizde denemek isterseniz üç alışkanlıkla başlayın.
Birincisi, faturanızda zaten dijital metin varsa onu kullanın, taramayı atlayın.
İkincisi, taramalarda en az iki farklı okuyucu çalıştırın ve her anlaşmazlığı bir insana gönderin.
Üçüncüsü, her şeyden önce satıcı adına bakın.
Küçük bir ipucu: 8 bitlik model dosyasını alın.
Denediğimiz en küçük dosya alıştırma faturalarında 75'ten 65'e düştü; bu bir ilk bulgu.

[PARAGRAPH:sinirlar]
Bitirmeden önce birkaç sınır.
Bunlar ABD doları cinsinden İngilizce faturalardı; tek model kullandık, ince ayar yapmadık.
Yazılımı kurarken yaygın tarama hatalarını önceki çalışmalarımızdan biliyorduk.
Oylamanın tamamının ne kadar sürdüğünü de ölçmedik.

[PARAGRAPH:kapanis]
Faturalarınız dijitalse, bu hafta kendi faturalarınızdan yirmisiyle deneyin.
Taramaysa, taslağı ona yazdırın, imzayı kendinize saklayın.
Sizin faturalarınızda en sık hangi bilgi yanlış çıkıyor?
