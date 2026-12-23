# 1.1.2.2-LORA — Özel test: MiniCPM5 1B ve LoRA eğitimi · Türkçe transkript

Seslendirme sırasıyla metin. 99 satır. Videoda İngilizce metin seslendirilir; bu metin onun Türkçe çevirisidir ve altyazı olarak kullanılır.

[PARAGRAPH:kanca]
MiniCPM5 çok küçük bir model ve tek başına gerçek taranmış faturalarda kötü.
Ona 300 fatura verdik, 34'ünü tamamen doğru çıkardı.
Biz de çevresine yardım kurduk, sonra onu eğittik.
Eğitim, kendi uydurduğumuz 2.000 faturayla yaklaşık altı dakika sürdü.
Sonuç 164'e çıktı.
Ama eğitim bizden bir şey de aldı.
Peki kendi küçük modelinizi eğitmeye ne zaman değer?

[PARAGRAPH:sonuc_temiz]
Kolay yığınla başlayalım: dijital metin olarak gelen temiz e-faturalar ve modelin özgün hâli.
Tamamen doğru demek, dört bilginin de tutması demek: numara, tarih, toplam ve satıcı.
Model bunu tek başına 200 faturanın 186'sında başardı.
Yazılımımız birkaç hatayı daha yakaladı ve sayıyı 195'e çıkardı.
Burada iş görür, yeter ki ara ara kontrol edin.
[PARAGRAPH:sonuc_gercek]
Gerçek taramalarda durum başka.
Eğitimle birlikte en iyi yöntemimiz 300 faturanın 164'ünü tamamen doğru çıkardı.
Bu, yaklaşık yüzde 55 demek.
Kalan 136 faturada en az bir bilgi yanlıştı.
Yani taramalarda onu taslak dolduran bir yardımcı gibi kullanın.
Her faturayı siz kontrol edin.
[PARAGRAPH:sonuc_kopru]
Buradan iki ders çıkıyor.
Küçük bir modeli ilk cevabıyla yargılamayın ve onu taramalarla yalnız bırakmayın.
Peki bir yığın ötekinden neden bu kadar zor?

[PARAGRAPH:neden_metin]
Model sayfayı hiç görmez; eline yalnız metin geçer.
Temiz e-faturada bu metin zaten kusursuzdur.
Taramada ise önce başka bir aracın görüntüyü okuması gerekir ve onun hataları modele geçer.
Yine de bozuk harfler işin yalnız bir parçası.
Kendi ürettiğimiz faturalara yapay tarayıcı hasarı eklediğimizde, yazılımımızla model yine 200'de 191'e ulaştı.
Gerçek sayfalar daha zor: yerleşim kalabalık, metnin sırası karışık.
[PARAGRAPH:neden_alan]
Peki hangi bilgi yanlış çıkıyor?
Taramaları eğitimden önce, taranmış arşivle birlikte gelen hazır metinle kontrol ettik.
Tarih işin kolay kısmıydı: model 287 tarihin 257'sini bildi.
Zayıf nokta satıcıydı: 251 satıcının yalnız 95'i doğruydu.
Bir sayfada çoğu zaman birkaç şirket adı geçer ve modelin birini seçmesi gerekir.
Alıştırma faturalarındaki bir ilk bulguya göre doğru ad çoğunlukla verdiğimiz listedeydi, ama model başkasını seçti.
Yani tek bir şeyi kontrol edecekseniz, satıcı adını kontrol edin.

[PARAGRAPH:adim_yazilim]
İlk adım yazılımımızdı.
Metinde bulduğu olası tarihleri, tutarları ve adları listeler.
Model bu listeden seçer, yazılım da seçimi metinle karşılaştırır.
Bu, sonucu 34'ten 69'a çıkardı.
İkisi de tek başına yetmiyor.
Daha önceki bir mühürlü sınavda, modelsiz yazılım 300 faturanın yalnız birini bildi.
[PARAGRAPH:adim_okuyucu]
İkinci adım daha iyi bir okuyucuydu, yani sayfa görüntüsünü metne çeviren araç.
Alıştırma faturalarında 12 okuma denedik ve en iyisini tuttuk.
Bu okuyucu sayfaya üç kat büyütülmüş hâliyle bakıyor.
Onunla sonuç 69'dan 90'a çıktı.
Daha iyi bir okuyucu iyi bir ilk adımdır, ama yine de yetmez.
[PARAGRAPH:adim_oylama]
Üçüncü adım bir oylamaydı.
Tek bir kusursuz okuyucu aramayı bıraktık ve aynı sayfanın dokuz ayrı okumasını kullandık.
Model her okuma için bir kez cevap verir; her bilgide çoğunluk kazanır.
114'e böyle ulaştık.
Hazır metne göre 54 faturayı düzeltti, 9'unu bozdu.
Farklı okuyucular farklı hatalar yapar; bu yüzden uzlaşmaları tek bir iyi okuyucudan daha değerlidir.
Bedeli, dokuz kat iş.

[PARAGRAPH:sinir_plato]
Fikir eklemeyi, işe yaramaz olana kadar sürdürdük; bu kez 261 alıştırma faturasında.
Orada dokuz okumalı oylama 106 aldı.
On bir okumayla sonuç 99'a düştü.
Satıcı adları için özel yazılım işe yaramadı; okumaların anlaşamadığı bilgileri modele yeniden sormak da.
Gerçek bir kazanç yoktu; modelin çevresini değiştirmeyi bıraktık.

[PARAGRAPH:lora_egitim]
Geriye modelin kendisi kaldı.
LoRA kullandık: özgün modelin üstüne küçük bir düzeltme katmanı ekleyen hafif bir eğitim türü.
Alıştırmada gördüğümüz tuzakları taşıyan faturalar uyduran bir program yazdık.
Bir sayfada birkaç şirket adı, eski bakiyeler ve bozuk harfler.
Eğitime tek bir gerçek fatura bile girmedi.
Uydurma 2.000 fatura yetti.
8.000 fatura, alıştırmada daha iyi sonuç vermedi.
[PARAGRAPH:lora_sonuc]
Sonra mühürlü sınav geldi; iki sürüme de aynı 300 taramayı verdik.
Dokuz okumalı oylama 114'ten 164'e çıktı.
Eğitim 68 faturayı düzeltti, 18'ini bozdu.
En çok, zayıf noktamız olan satıcı adı düzeldi: 251 satıcıda 123'ten 165'e.
Eğitilmiş model tek okumayla 131 aldı.
Bu, eğitimsiz dokuz okumayla aşağı yukarı aynı düzeyde.
[PARAGRAPH:lora_bedel]
Ama eğitimin bir bedeli oldu.
Yeni 200 temiz faturada özgün model, yazılımımızla 198'ini doğru çıkardı.
Eğitilmiş model 189'da kaldı.
Yazılım olmadan 191'den 148'e düştü.
Yanlışların çoğu vergi tutarındaydı; eğitimimiz vergiyi hiç sormamıştı.
Bu yüzden iki dosyayı da saklayın: taramalar için eğitilmiş modeli, temiz faturalar için özgün modeli.

[PARAGRAPH:nerede_evet]
Peki biz bunu nerede kullanırdık?
Her tedarikçinin şablonu farklı olsa bile dijital faturalar uygun bir iş.
Birçok farklı şablonda özgün model tek başına 135 faturanın 129'unu bildi.
Temiz faturanın tamamını, her kalem satırıyla birlikte de istedik.
Yazılımımızla 200 faturanın 180'i tamamen doğru geldi; kontrolle birlikte işe yarar.
[PARAGRAPH:nerede_hayir]
Hiçbir taramada tek başına çalışmasına izin vermeyin.
Fazladan tarih ve tutarların doğrularla yarıştığı kalabalık sayfalarda da dikkatli olun.
Ürettiğimiz en zor sayfalarda özgün model, yazılımla bile 200'de 149'a ulaştı.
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
Bunlar ABD doları cinsinden İngilizce faturalardı ve tek model kullandık.
Yazılımı ve eğitim faturalarını hazırlarken yaygın tarama hatalarını önceki çalışmalarımızdan biliyorduk.
Daha önceki 300 taramada aynı oylama eğitimsiz 107 almıştı; yani sayıların biraz oynamasını bekleyin.
Oylamanın tamamının ne kadar sürdüğünü de ölçmedik.

[PARAGRAPH:kapanis]
Faturalarınız dijitalse, bu hafta kendi faturalarınızdan yirmisiyle deneyin.
Taramaysa, taslağı ona yazdırın, imzayı kendinize saklayın.
Sizin faturalarınızda en sık hangi bilgi yanlış çıkıyor?
