# 1.1.2.1-1 — Özel test: Gemma 3 1B, 1. bölüm · Türkçe transkript

Seslendirme sırasıyla metin. 135 satır. Sayı, harf ve sürümler seslendirme için okunuşuyla yazılmıştır. İngilizce seslendirme metni bu Türkçe metinden yazılmıştır.

[PARAGRAPH:kanca]
Kendi ürettiğimiz temiz faturalarda iki yüz faturanın iki yüzü eksiksiz çıkıyor.
Gerçek taranmış faturalara geçince aynı düzenek üç yüzde kırk altıda kalıyor.
Üstelik kendi bilgisayarımızda çalışan bu bir milyar parametreli Gemma üç modeline hiç ince ayar yapmadık.
Yalnız kâğıt değişti ve sonuç tepetaklak oldu.
Daha şaşırtıcısı, bu tabloda asıl yükü küçük model taşımıyor; geliştirme sırasında umut veren sonuçlar bile hiç görülmemiş gerçek faturalara geçilince sertçe düşüyor.
Peki bir milyar parametreli bu küçük modelden, ince ayar yapmadan, faturadan bilgi çıkarmada en fazla ne alınır?

[PARAGRAPH:hukum_ozet]
İlk cevabı doğrudan sayıyla verelim: gerçek taranmış faturalarda doğrulayıcı yazılım tek başına üç yüzde on fatura buluyor.
Modele bağlanınca otuz altı fatura kazanılıyor, hiçbiri bozulmuyor.
Kapsamımızı baştan sabit tuttuk: bir milyar parametre, ince ayarsız, kendi bilgisayarımızda bu modelin sınırını aradık.
Kendi ürettiğimiz yapay faturalarda ve çok şablonlu yapay düzenlerde model ile yazılım birlikteliği yüksek bir tepeye çıkıp orada rahatça duruyor.
Gerçek taranmış faturalarda tablo tamamen değişti.
Asıl kazanç yine yazılımdan geliyor.
Başlarken kendi ürettiğimiz zorlu faturaların gerçek ofis belgelerini yeterince temsil ettiğini beklemiştik.
Oysa sonuç, yapay dünya ile gerçek kâğıt arasında derin bir uçurum gösterdi; çünkü gerçek belgelerdeki düzensizlik kurallı üreteçlere benzemiyor.
Peki modelin payı ile yazılımın payını karıştırmadan nasıl ayırıyoruz?

[PARAGRAPH:yontem_kollar]
Aynı faturayı modele tek başına verdiğimizde başka, yazılımla verdiğimizde bambaşka sonuçlar çıktı.
Ölçüyü en baştan üç kola ayırdık.
İlk kolda yalnız modelin cevabı var, ikinci kolda ise cevabı belgeye karşı sınayan yazılım ekleniyor.
Üçüncü kolda ise yalnız salt yazılımı ölçtük.
Bir faturanın katı puanda doğru sayılması için sorulan bütün alanların tek geçerli veri yapısında eksiksiz ve hatasız tutması gerekiyor.
Tek harf kayarsa fatura sıfır alıyor.
Bu ilk parçada faturayı okuyan aracı hiç değiştirmedik; arşivden gelen hazır metinle yalnız modelin ve doğrulayıcı yazılımın sınırını aradık.

[PARAGRAPH:kurallar_sinav]
Geliştirme faturalarına aşırı uyum sağlamak büyük tuzaktır.
Bunu önlemek için her düzeyin sınav kümesini en baştan ayırdık.
Kodu ve kabul ölçütlerini koşumdan önce dondurup mühürlü sınavı hiç görülmemiş gerçek ve yapay faturalarda yalnız bir kez koşuyoruz.
Bu ayrımın bizi yavaşlatsa da gerçeği korumasını beklemiştik.
Gerçekten de tek seferlik bu mühürlü duvar, çalışma boyunca kendi kendimizi kandırmamızı önleyen en sağlam güvence oldu.
Peki yazılım yapay faturalarda ne yapıyor?

[PARAGRAPH:yapay_temel]
Model örneksiz çalışınca katı puanda sıfır aldı.
Çünkü doğru bildiği alanları bile kod çitlerinin içine sarıp paketliyordu.
Önüne iki örnek konuşma koyup belgeyi talimattan önce verince bu biçim engeli kalktı.
Cevabı belgeye karşı sınayan doğrulayıcı yazılımı da ekleyince mühürlü sınavdaki temiz faturalarda iki yüz faturanın iki yüzü eksiksiz ve doğru çıktı.
Bozuk metinlerde yüz doksan yedi fatura tutuyor.
Tuzaklı ve ağır bozuk metinlerde ise sonuç yüz seksen oluyor.
Buradaki kritik ayrım açıktır.
Ağır gürültüdeki o büyük sıçramayı modelin kendisi değil, metin modele gitmeden önce karışan harf ile rakamları temizleyen girdi yazılımı sağlıyor.

[PARAGRAPH:karma_ve_sablon]
İş bölümü en çıplak biçimde iletilmiş e-postalar, alıntılar ve çoklu vergi satırları içeren karma fatura düzeninde açıkça ortaya çıkıyor.
Mühürlü sınavda yalnız model iki yüzde altıda kaldı.
Yazılım eklenince sonuç altıdan yüz seksen yediye çıktı.
Model bu belgelerde fatura numarasını ve satıcıyı rahatça okuyabiliyor, ama çoklu vergi satırlarını toplayıp tek tutara indirmeyi hiç başaramıyor.
Vergi alanını neredeyse hep yazılım hesapladı.
Elli şablonlu yapay kümede ise bu birliktelik mühürlü sınavda yüzde seksen altı başarım yakalıyor.
Bütün yapay düzeylerde istem biçimini, örnek sayısını, şema kısıtlamasını ve yeni temizlik fikirlerini sırayla sınadık.
Son denemeler kazanç getirmedi; bu düzeylerde fikirler tükendi.

[PARAGRAPH:tam_okuma]
Bütün ürün kalemlerini çıkardığımız tam okumada model tek başına neredeyse tamamen çöküyor.
İlk yazılım bile salt yazılımın gerisinde kalmıştı.
Hataları tek tek inceleyince ürün kodunu açıklamanın içine karıştırma sorununun yalnız Gemma üç modeline özgü olmadığını açıkça gördük.
Sorun doğrudan tablo yapısından kaynaklanıyor.
İki ayrı modelde işe yarayan ortak belge yazılımı temiz tam okumayı yüz altmış faturaya taşıyor.
Üzerine Gemma üç modeline özgü satır ayıklama katmanlarını eklediğimizde ise mühürlü sınavda yüz yetmiş dört faturaya ulaştık.
Hiç doğru fatura bozulmadı.
Ancak metin bozulup ağır gürültü bindiğinde bu ortak yazılım bile tam okumayı günlük kullanıma uygun bir düzeye çıkaramıyor.
Küçük modelin temiz kalem tablosunu rahatça çözmesini beklemiştik.
Oysa bütün kalemlerin tek faturada eksiksiz tutması üstel biçimde zorlaşıyor; asıl yükü yine ortak belge yazılımı taşıyor.
Peki kendi ölçüm düzenimiz ne kadar kusursuzdu?

[PARAGRAPH:olcu_kusurlari]
Gerçek faturalara geçmeden önce kendi hatamızı açıkça koyalım: ilk ölçüm turundaki bazı sonuçlarımız doğrudan ölçüm kusurlarımız yüzünden hatalıymış.
Bağımsız hakem incelemesi ciddi açıklar buldu.
Birincisi, gerçek faturada iki ayrı sınav kümesi sandığımız dosyalar aynı belgeleri sırayla çekiyor ve küçük kümenin tamamı büyüğün içinde kalıyordu.
İkincisi, elli şablonlu yapay faturalarda modele örnek diye verdiğimiz belgeler saklı sınavdan seçilmiş.
Üstelik yükleyicimiz sayfada basılı olmayan şablon artığı metinleri de modele vermişti.
Suçladığımız veri çelişkileri kendi kusurumuzdu.

[PARAGRAPH:kusur_duzeltme]
Yalnız model sütununa da yazılımın girdi temizliği karışmıştı.
Tuzak ve ağır gürültüde saf model iki yüzde seksen aldı.
Temizlik karışınca sonuç yüz yetmiş görünüyordu.
Ayrıca sonuç kartına başka bir modelin katmanları sızmış, aynı fikrin küçük varyantları da birbirinden ayrı deney gibi sayılmıştı.
Eski doğrulayıcı yazılımdaki kaçış karakteri hatası yüzünden ön kayıtlı bir sınavımız göz göre göre düştü.
Bütün eski hükümleri geri çekip kümeleri belge, yerleşim ve satıcı düzeyinde kesin biçimde ayırıyoruz.
Bu kusurların geri dönmesini engelleyen otomatik sınamalar yazıp bütün ölçümleri en baştan yeniledik.
Ölçüm aracımızın baştan sağlam olduğuna güvenmiştik.
Oysa dışarıdan bir hakem gözü olmadan kendi kör noktalarımızı göremediğimiz ortaya çıktı; bu temizlik kalan bütün sayıları güvenilir kılıyor.
Temiz bu cetvelde gerçek fatura bize ne gösterir?

[PARAGRAPH:gercek_hatalar]
Kamu arşivlerinden derlenmiş, doğru cevapları işaretli gerçek fatura kümesine geçince tablo ansızın sertleşiyor.
Geliştirmede on beş fikir ailesi denedik.
Bunların on üçü kazanç getirmedi; alan alan sorma ile antet kuralı olmak üzere ikisi sonucu doğrudan geriletti.
Yalnız iki fikir işe yarıyor: kelimeleri sayfadaki satır ve sütun konumlarına göre yeniden dizmek ve yazılımın bulduğu adayları listeleyip seçimi modele bırakmak.
İkisini birleştirince geliştirmede yüzde yirmi dört buçuk düzeyine çıktık.
Peki kalan dörtte üçlük kayıp nereden geliyor?
Üç kademeli ölçüm çarpıcı bir ayrım verdi.
Hazır metindeki karakter okuma hataları toplam kayıpta tek başına yaklaşık on puan tutuyor.
Sayfa düzeninin bozulması ise yalnız iki ila dört puanlık iz bıraktı.

[PARAGRAPH:gercek_darbogaz]
Başka bir deyişle, sayfa düzeni ve metin okuması kusursuz olsa bile geliştirme kümesindeki gerçek faturaların üçte ikisi hâlâ yanlış çıkıyor.
Asıl sorun doğru adayı seçememektir.
Model çoğu zaman fatura tarihi yerine vade ya da sipariş tarihini alıyor.
En büyük darboğazı ise satıcı adı oluşturuyor.
Geliştirme sırasında denediğimiz alan tanımları, şema kısıtlamaları, benzer örnekler ve geri besleme döngüleri bu satıcı adı engelini hiç aşamadı.
Biz bu düşüşün neredeyse tamamının kötü taramadan doğduğunu beklemiştik.
Oysa tablo, küçük modelin karmaşık gerçek düzende hangi bilginin kime ait olduğunu ayırt etmekte zorlandığını gösteriyor.
Peki bu yüzde yirmi dört buçukluk sonuç hiç görülmemiş faturalarda korunuyor mu?

[PARAGRAPH:muhurlu_cokusu]
Asıl sürpriz burada açıldı.
Geliştirmede en iyi hattımız yüzde yirmi dört buçuktaydı.
Mühürlü sınavda bu sonuç yüzde on beş virgül üçe düştü.
Üç yüz gerçek faturadan oluşan bu sınavda ön kayıtlı ölçütümüz tutmadı.
Sınavı ikiye bölünce neden netleşiyor.
Geliştirme sırasında benzer yerleşimini gördüğümüz faturalarda sonuç yüz elliden otuz iki olarak uyumlu kaldı.
Ancak ne yerleşimini ne de satıcısını daha önce gördüğümüz yeni faturalarda sonuç yüz elliden on dört düzeyinde kalıyor.
Bu yalnız yüzde dokuz demektir.
Demek ki gerçek fatura için yazdığımız doğrulayıcı yazılımın kazancı farkında olmadan tanıdık yerleşimlere uyum sağlamış ve yeni bir faturaya taşınmamış.

[PARAGRAPH:muhurlu_katki]
Yine de modelin kendi payını doğru kaydetmek gerekiyor.
Mühürlü sınavda salt yazılım yalnız on fatura çıkarabildi.
Modeli eklemek ise tek doğru faturayı bile bozmadan toplamı kırk altıya taşıdı.
Alan bazında baktığımızda tarih ve toplam tutar görece yüksek gidiyor; satıcı adı ise dört alan içinde en sert kırılan halka olarak kalıyor.
Yeni yerleşim kaybının en fazla on puanla sınırlı kalacağını öngörmüştük.
Gerçek fark on iki puanı buldu.
Çünkü küçük model ile kural tabanlı yazılımın ortak gücü yabancı bir fatura düzeninde çabuk çözülüyor.
Peki yanlış faturaları yakalayıp insana yönlendiren bir şüphe kapısı ya da daha hassas ağırlık dosyaları durumu kurtarıyor mu?

[PARAGRAPH:suphe_kapisi]
İkinci ön kayıtla yanlışları yakalayan bir şüphe kapısı kurduk, ama sonuç pratikte olumsuz oldu.
Bu düzenekte her faturayı insan görür.
Kapı, belgede kanıtı zayıf ya da çelişkili gördüğü faturaları kenara ayırınca geçen faturaların doğruluğu yüzde otuz altı virgül yediye yükseliyor.
Fakat faturaların yüzde doksanı insan incelemesine gidiyor.
Otomatik geçen o küçük dilimin de neredeyse üçte ikisi hâlâ yanlış çıktı.
Yeni yerleşimlerde ise kapıdan geçen faturaların doğruluğu yüzde on sekizde kalıyor.
Şüphe kapısı güvenli bir yol açmıyor.

[PARAGRAPH:agirlik_ve_guncel]
Daha az sıkıştırılmış, daha hassas ağırlık dosyalarına geçsek sonuç yükselir mi diye beş farklı ağırlık sürümünü aynı belgelerde karşılaştırdık.
En küçük dosyadan tam hassasiyetli sürüme kadar hiçbir ağırlık yazılımlı hatta anlamlı bir fark yaratmadı.
En küçük dosya zaten yetiyor.
Son yan kanıt olarak yakın tarihli, çok sayfalı yedi güncel yayın faturasını denedik.
Tek doğru bile alamadık.
Çarpıcı olan şudur: model yedi faturanın beşinde uzun belgeyi hiç okumuyor, doğrudan istemdeki örnek faturanın cevabını kopyalıyor.
Biz en azından daha hassas ağırlığın ya da bir şüphe kapısının gerçek belgede biraz nefes aldıracağını beklemiştik.
Sonuç, sorunun sıkıştırma kaybından gelmediğini gösterdi.
Peki bütün bu bulgular birleştiğinde bu model hangi koşulda kullanılabilir ve sınırımız tam olarak nerede duruyor?

[PARAGRAPH:sinir_beyani]
Bütün bu testlerin gösterdiği tablo tek bir genel hükme sığmıyor; çünkü sınır işin türüne ve diline göre keskin biçimde ayrılıyor.
Yazılım hattımız yalnız İngilizce, Amerikan doları para birimli ve nokta ondalık ayraçlı faturalara göre kuruldu.
Türkçe ya da Avrupa biçimli bir faturada bu hat çalışmıyor ve model tek başına kalıyor.
İnce ayar hiç denemedik, metin okuyucuyu da sabit tuttuk.
On beş fikir ailesini geliştirmede sınayıp mühürlü sınavı donmuş hatla bir kez koştuktan sonra, bu modelden fazlası çıkmaz demiyoruz; elimizdeki kanıtla yalnız bu yöntemlerle, bu kadar diyoruz.
Kurallarla desteklenen küçük modelin gerçek faturalarda işe yarar eşiğe yaklaşmasını umuyorduk.
Sonuç yapayda güçlü, yabancı gerçek faturalarda güvensiz bir sınır çizdi.
Yazılımı sonuna kadar ilerlettik; peki gerçek faturadaki sonraki somut soru nedir?

[PARAGRAPH:kapanis_kopru]
Bu uzun koşudan kalan en net mühendislik dersi şudur: sentetik testlerdeki tam puanlar ve geliştirme yükselişleri hiç görülmemiş gerçek bir fatura için garanti vermez.
İlk parçada modeli değiştirmedik, ince ayar yapmadık, hazır metinle yazılımı ve istemi sonuna kadar ilerlettik.
Gerçek faturada yüzde on beş virgül üçte kaldık.
Oysa kendi ölçümümüz, hatanın yaklaşık on puanının doğrudan metni okuma aşamasından geldiğini gösteriyor.
Peki asıl sorun okumada mı?
İkinci parçada aynı faturaların karşısında bu kez modeli değil, sayfayı okuyan yerel ve görsel dil okuyucularını değiştirip sonucu nereye taşıdıklarına bakıyoruz.
