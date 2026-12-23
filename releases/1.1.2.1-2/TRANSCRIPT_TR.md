# 1.1.2.1-2 — Özel test: Gemma 3 1B, 2. bölüm · Türkçe transkript

Seslendirme sırasıyla metin. 155 satır. Sayı, harf ve sürümler seslendirme için okunuşuyla yazılmıştır. İngilizce seslendirme metni bu Türkçe metinden yazılmıştır.

[PARAGRAPH:kanca]
Bir milyar parametrelik, bugünün ölçüsüyle eski sayılabilecek küçük bir model.
Gerçek, taranmış faturalarda yazılımsız yalnız yüzde dokuzu doğru çıkarıyor.
Biz bu modelin yanına yazılım ve iyi bir okuyucu koyduk.
Mühürlü sınavda oran yüzde otuz altıya çıkıyor.
Ek aramalarla bu oran yüzde kırk dört virgül yediye kadar uzanır.
Modelin kendisine ise hiç dokunmadık.
Peki bu sıçrama nereden geldi, ve sizin işinize hangisi yarar?

[PARAGRAPH:yontem_iki_adim]
Faturadan bilgi çıkarmak iki adımdır.
Birinci adımda bir araç faturanın resmini düz metne çevirir.
Biz bu araca okuyucu diyoruz.
İkinci adımda Gemma bu metinden dört bilgiyi çıkarır: fatura numarası, tarih, toplam tutar ve satıcının adı.
Gemma, Google'ın açık model ailesinin küçük bir üyesi.
Kendi bilgisayarımızda çalıştı, onu hiç yeniden eğitmedik.
Değiştirdiğimiz her şey modelin çevresinde.

[PARAGRAPH:yontem_sinav]
Ölçüm için daha önce hiç görülmemiş üç yüz gerçek fatura kullandık.
Çoğu eski arşivlerden gelen taranmış kâğıtlar.
Kurallar koşudan önce yazılıp mühürlendi, yani sonucu görünce değiştirilemez.
Bir fatura ancak dört bilginin dördü de doğruysa doğru sayılır.
Bu, sert bir ölçü.
Tarihi doğru, satıcıyı yanlış bulan bir cevap sıfır puan alır.

[PARAGRAPH:basamak_tek_basina]
Merdivenin ilk basamağı Gemma'nın kendisi.
Arşivin faturayla birlikte verdiği hazır metni Gemma'ya verdik, yanına hiçbir yazılım koymadık.
Doğru çıkan fatura yirmi yedi, yani yüzde dokuz.
Bu sayı ön kayıtta yoktu.
Kayıtlı cevapları yazılımsız yeniden saydık.
Başlangıç noktası düşük, ama bu bir milyar parametrelik bir model için şaşırtıcı değil.
Asıl soru, bu sayıyı ne kadar yukarı taşıyabildiğimiz.

[PARAGRAPH:basamak_duzeltme]
İlk destek küçük bir düzeltme yazılımı.
Gemma'nın cevabını alır, tarihi ve tutarı tek bir biçime sokar.
Sonra cevabı faturadaki yazıyla karşılaştırır, açık bir uyumsuzluk varsa düzeltir.
Bu yazılım tek başına hiçbir faturayı okuyamaz.
Ama Gemma'nın cevabını toparlayınca doğru fatura yirmi yediden kırk dörde çıkıyor.
Ders şu: küçük modelin cevabını olduğu gibi kullanmayın, arkasına bir düzeltici koyun.

[PARAGRAPH:basamak_aday_listesi]
İkinci destek daha akıllıca.
Yazılım faturayı önceden tarar ve her bilgi için olası değerleri listeler.
Mesela faturadaki bütün tarihleri ve bütün tutarları.
Gemma'ya artık "bul" demiyoruz, "bu listeden seç" diyoruz.
Düzeltme yazılımıyla birlikte doğru fatura altmış beşe çıktı.
Bu, mühürlü sınavın resmî sonucu.
Ders şu: küçük bir modele açık uçlu soru sormak yerine seçenek verin.
Seçmek, aramaktan kolaydır.

[PARAGRAPH:basamak_okuyucu]
En büyük sıçrama okuyucuda geldi.
Arşivin hazır metni birkaç yıl önce, başka bir araçla çıkarılmış.
Biz bunun yerine faturanın resmini yeniden okuttuk.
Okuyucu olarak mini si pi em o si ar adlı bir o si ar modelini seçtik.
O si ar modeli, yalnız yazı okumak için eğitilmiş küçük bir model.
Kendi bilgisayarımızda çalışıyor.
Aynı Gemma, aynı yazılımla doğru fatura altmış beşten yüz sekize çıktı.
Elli bir fatura düzeldi, yalnız sekizi bozuldu.
Bu, mühürlü sınavdaki en güçlü fark.

[PARAGRAPH:okuyucu_neden]
Bu okuyucu rastgele seçilmedi.
Geliştirme faturalarında on beş okuyucuyu yarıştırdık.
Aralarında yalnız yazı okuyan o si ar modelleri de var, resmi bütün olarak anlamaya çalışan görsel okuma modelleri de.
Kazanan o si ar modeli oldu.
Mühürlü sınavda da sıra aynı kalıyor.
Genel amaçlı bir görsel okuma modeli doksan beş doğruda kalır.
İki okuyucunun metnini birden vermek yüz ikide durdu, tek okuyucuyu geçemedi.
Bizce nedeni şu olabilir: fatura için asıl iş yazıyı doğru okumak, resmin anlamını çözmek değil.
Bunu ayrıca ölçmedik.

[PARAGRAPH:iki_kaldirac]
Şimdi iki desteği yan yana koyalım.
Yalnız iyi okuyucu, yazılımsız, yirmi yediyi elli dörde çıkarıyor.
Yalnız yazılım, hazır metinle, yirmi yediyi altmış beşe çıkarıyor.
İkisi birlikte yüz sekiz.
Yani iki kaldıraç birbirinin yerine geçmiyor, üst üste biniyor.
Ders şu: önce iyi bir okuyucu seçin, sonra modelin cevabını yazılımla daraltın.

[PARAGRAPH:azami_arama]
Buradan sonraki iki basamak ilk bulgudur, kesin hüküm değildir.
Çünkü bu aramanın kuralları önceden mühürlü değil.
Önce beş farklı okuyucuyu ayrı ayrı çalıştırdık.
Her bilgi için çoğunluğun cevabını aldık, tıpkı bir kurulun oylaması gibi.
Bu yolla doğru fatura yüz yirmi dokuza çıktı.
Tek okuyucudan yirmi bir fazla.
Bir uyarı da var: beş okuyucu çalıştırmak beş kat iş demek.

[PARAGRAPH:satici_yazilim]
Son basamak satıcı adı için yazdığımız yazılım.
Hatalara baktığımızda en çok satıcı adında düştüğümüzü gördük.
Yazılımın iki parçası işe yaradı.
Birincisi ad olmayan cevapları eliyor, mesela "ödemeyle birlikte iade edin" gibi kalıp sözleri ya da adres satırlarını.
İkincisi yarım kalan adı faturadaki satırdan tamamlıyor.
Hiç kullanılmamış yeni faturalarda doğru fatura yetmiş birden yetmiş dokuza çıktı.
Mühürlü faturalarda ise yüz yirmi dokuz, yüz otuz dörde yükseldi.
Bu son adım küçük ve anlamlı değil, ama yön doğru.

[PARAGRAPH:merdiven_ozet]
Merdivenin tamamına birlikte bakalım.
Gemma tek başına yüzde dokuzda başladı.
Düzeltme yazılımı, aday listesi, iyi bir okuyucu, oylama ve satıcı yazılımı ekledik.
Sonunda oran yüzde kırk dört virgül yedide durdu.
Bunların içinde iki sıçrama özellikle önemli: aday listesi ve o si ar modeli.
İkisi de modelin dışında.
Bu kadar küçük bir model, doğru destekle gerçek ve eski faturaların neredeyse yarısında bütün bilgileri doğru buluyor.
Küçük modellerle neler yapılabileceğini en iyi bu merdiven gösteriyor.

[PARAGRAPH:hata_alanlari]
Peki geri kalan faturalar nerede düşüyor?
Dört bilgiye ayrı ayrı baktık.
Tarih neredeyse hep doğru, yüzde doksan bir virgül yedi.
Fatura numarası ve toplam tutar yüzde seksen iki civarında.
Satıcının adı ise yüzde kırk sekiz virgül dörtte kalıyor.
Yanlış faturaların çoğunda yalnız bir bilgi hatalı ve o bilgi çoğu zaman satıcının adı.
Faturada birden çok kurum yazar: satıcı, müşteri, aracı ajans, ödeme adresi.
Gemma bunların hangisinin satıcı olduğunda zorlanıyor.

[PARAGRAPH:okuma_mi_karar_mi]
Bunun okuma hatası olup olmadığını sınadık.
Aynı üç yüz faturada etiketli yerlerin harflerini insanın yazdığı doğru metinle değiştirdik.
Yani okumayı kusursuz yaptık.
Bu da ilk bulgu.
Harfler kusursuzken bile satıcı adında oran yüzde kırk yedi virgül beş.
Yani sorun okumak değil, karar vermek.
Ders şu: satıcı adını önemsiyorsanız o alanı insan denetimine ayırın.
Bizce sıradaki kaldıraç, modele bu kararı öğretmek, yani ince ayar.
Onu henüz denemedik.

[PARAGRAPH:iki_okuyucu_denetim]
Bir pratik ipucu daha.
Yanlış bir fatura çoğu zaman doğru gibi görünür.
Tek okuyucuyla yanlış çıkan yüz doksan iki faturanın hiçbiri kendini belli etmedi.
Çözüm basit: iki farklı okuyucu kullanın.
İkisinin cevabı ayrışırsa fatura insana gitsin.
Bu düzende fark edilmeyen yanlış kırk dörde iniyor.
Bedeli ise faturaların yüzde altmış bir virgül yedisinin insana gitmesi.
Yanlışın pahalı olduğu bir işte bu takas değer.

[PARAGRAPH:kullanim_karari]
Peki bu model nerede kullanılır?
Kendi ürettiğimiz temiz, dijital e-faturalarda Gemma iki yüz faturanın iki yüzünü doğru çıkardı.
Orada rahatça iş görür.
Taranmış eski faturada ise tek başına bırakılmamalı.
Orada insanın kontrol ettiği hızlı bir yardımcıdır.
Bu sonuç Gemma'nın kötü bir model olduğunu söylemez.
Söylediği şu: küçük bir model, doğru işe ve doğru desteğe yerleştirildiğinde gerçek bir iş yükünü taşıyabiliyor.

[PARAGRAPH:pratik_bedel]
Bunu kendi bilgisayarınızda kurarsanız bedeli okuyucu belirler.
O si ar modeli bir sayfayı ekran kartında saniyenin altında okudu.
Ekran kartı olmayan bir işlemcide aynı sayfa yaklaşık on bir saniye sürüyor.
Gemma'nın kendi işi ise iki durumda da saniyenin altında.
Bir not daha: Windows'un ücretsiz yerleşik o si ar'ı, arşivin hazır metninin de gerisinde kaldı.
Bu süreler ofis bilgisayarında değil, sunucuda ölçüldü.

[PARAGRAPH:tutmayan_fikirler]
Her fikir tutmadı.
İki parça boyunca on beş fikir ailesi denedik.
On üçü gerçek faturada kazanç getirmiyor.
Bilgileri tek tek sormak sonucu geriletti.
Aynı soruyu beş kez sorup çoğunluğa bakmak ise sonucu değiştirmez, maliyeti beş katına çıkarır.
Ödeme satırındaki kurumu satıcı saymamak da geriletti, çünkü o satırda bazen gerçek satıcı yazıyor.
Gemma'ya seçenek listesi verip satıcıyı ayrıca sorduğumuzda, cevapların çoğu listedeki ilk seçenek oldu.

[PARAGRAPH:yolda_takildik]
Kendi düzenimiz de birkaç kez takıldı.
Aynı adı taşıyan iki tablo dosyamız vardı.
Yanlış dosyayla bir sonuç sıfır çıkıyor, doğrusu ise yetmiş bir.
Bir gece başka bir iş modelimizi bellekten attı ve on yedi okumayı yeniden yaptık.
Puanlama kodumuzda iki hata, sayı listemizde de yutulmuş iki sayı vardı.
Hepsi düzeltildi ve her biri otomatik bir sınamaya bağlı.
Ders basit: sayıyı üreten düzeneği sınamadan sayıya güvenmeyin.

[PARAGRAPH:calisma_sinirlari]
Bu sonuçların sınırlarını da bilin.
Tüm faturalar tek dilde ve tek para biriminde.
İlk bulgu dediğimiz sayıların kuralları önceden mühürlü değil.
Satıcı yazılımını ayrı faturalarda kurduk.
Önceden yazdığımız seçim kuralı onu seçmedi, mühürlü faturalara ayrıca bir kez baktık.
O faturalar daha önce görülmüştü, bu yüzden bu bakış bağımsız bir sınav sayılmaz.
Beş okuyucuyu çalıştırmanın süresini ve bellek ihtiyacını ölçmedik.

[PARAGRAPH:kapanis_cikarim]
Üç dersi bir kez daha sıralayalım.
Bir: küçük modele soru sormak yerine seçenek verin.
İki: iyi bir okuyucu, en büyük sıçramayı getiriyor.
Üç: kalan zorluk okumak değil, karar vermek.
Modelin kendisine dokunmadan yaklaşık beş katı yol aldık.
Sıradaki kaldıraç ince ayar ve onu henüz denemedik.
Bir milyar parametre, sıradan bir bilgisayar ve iyi bir yazılımla bunlar yapılabiliyor.
Sizin faturalarınızda hangi bilgi en çok sorun çıkarıyor?
