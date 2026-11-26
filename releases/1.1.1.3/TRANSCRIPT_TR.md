# 1.1.1.3 — Fatura ortak testi, 3. grup · Türkçe transkript

Satır = cümle. Sesler: `[VOICE:HOOK]` kanca, `[VOICE:NARRATOR]` anlatıcı, `[VOICE:CLOSER]` kapanış. 109 cümle. Sayı, harf ve sürümler seslendirme için okunuşuyla yazılmıştır. Türkçe izleme altyazısının kaynağı budur.

[VOICE:HOOK] [PARAGRAPH:kanca]
Ortak test motoru arenamızın üçüncü ve son grup günündeyiz; bu kez arenaya ortak testin en büyük üç modeli çıktı.
Bu grupta bir yandan faturanın tamamını okuma işinde, yani zor testimizde iki yüz faturanın yüz elli birini eksiksiz çıkararak saf yazılımı yakalayan ilk modeli görüyoruz; diğer yandan ise üzerine kurulduğu temel model iki yüz faturanın yüz doksan ikisini doğru okurken, katı puanlamada tabloda sıfırla duran bir damıtma modeliyle karşılaşıyoruz.
Bozulmuş faturalarda ise saf yazılım elli beşe gerilerken bu grubun iki modeli yüz kırk üç ve yüz kırk dört doğru okumayla saf yazılımın iki katından fazlasına ulaşıyor.
Ortak test süreci maksimum verim almaktan öte hata tespitine yönelik olmasına karşın bu son grupta da çok çarpıcı sonuçlar elde ettik.
Gelin beraber inceleyelim.
Başlıyoruz!

[VOICE:NARRATOR] [PARAGRAPH:turnusol]
Kanalımıza doğrudan bir test videosundan, belki bir model adını aratarak gelenler için baştan bir şey söyleyelim: ortak test bir turnusol kâğıdı gibi çalışıyor.
Bütün modellere aynı istemi, aynı kuralı ve aynı cevap biçimini veriyoruz; amacımız bir modeli mahkûm etmek değil, hangi modelin nerede takıldığını ve takılmanın sebebinin model mi, yoksa bizim kurduğumuz paket mi olduğunu ayırmak.
Bu yüzden bazı düşük puanlar modelin okuma becerisinden değil, cevabın bizim beklediğimiz biçimde paketlenmemesinden geliyor; bunları gördüğümüz yerde tek tek işaretliyoruz.
Ortak testte takılan modeller, sonraki özel test videolarında, test motorumuz o modele göre ayarlanarak yeniden sınanacak.

[PARAGRAPH:hesap]
Önce bu testin kurallarını koyalım ki sonuçları birlikte okuyabilelim.
El-El-Em Test Office'in Belge Tarama dalında, fatura konusunun üçüncü ve son ortak testine üç model girdi.
Üç modele de önceki iki gruptaki yedi modelin gördüğü aynı iki yüz faturayı verdik.
Böylece iki model arasında çıkan fark faturadan değil, modelin kendisinden geliyor.
Testi iki kademeye ayırdık.
İlk kademede faturanın beş temel bilgisini sorduk: numara, tarih, satıcı, vergi ve toplam.
İkinci kademede ise kalemleriyle birlikte faturanın tamamını istedik.

[PARAGRAPH:puan]
İki farklı puanlama sistemi kullanıyoruz.
İlki katı sistem.
Doğru cevabı belirli bir şekil şartı ile talep ediyoruz.
Bir modeli baz alan uygulama çalışırken sorun çıkmaması için modellerin bu şekil şartına bağlı kalması gereklidir.
İkincisi ise esnek sistem.
Bu sistemde şekil şartına takılmadan doğru içerik kontrolü yapıyoruz.
Bu iki farklı okuma hem model yetenekleri hem de modele verilmesi gereken yazılım desteği türü ve miktarı hakkında bize kıymetli bilgiler getiriyor.
Karşılaştırmayı bir kademe daha geliştirmek adına saf yazılımı da koşturduk ve iki yüz temiz faturada her iki kademede de aldığı yüz kırk iki doğru sonucu genel değerlendirmeye dahil ettik.
Saf yazılımın zor testte de yüz kırk iki doğruda durduğunu özellikle hatırlatalım; çünkü bu grupta tam okumayı konuşurken ona yeniden döneceğiz.

[PARAGRAPH:ortam]
Test süreci Asus ProArt HN7306 modeli bilgisayarımızda, cihaz şarjdayken ve güç modu olarak tüm ayarların maksimumda tutulduğu manuel mod seçiliyken yapılmıştır.
Ölçümlere dair sadece sonuç verilerini değil, hız verilerini de paylaşacağız.
Bu grubun temiz metin koşusunu iki gün arayla tamamladığımız için güç ayarının hızı etkileyip etkilemediğini ayrıca kontrol deneyiyle sınadık ve hiçbir fark olmadığını doğruladık.

[VOICE:NARRATOR] [PARAGRAPH:modeller]
Bu grupta ortak testin en büyük üç modeli var; ikisi yaklaşık iki milyar parametre boyutunda, MiniCPM beşin büyük kardeşi ise iki buçuk milyar parametreyle ortak testin en büyüğü.
Üçünü de kü dört nicemlemesiyle, aynı ayarlarla koşturduk.

[PARAGRAPH:distill]
İlk model topluluktan empero-ai tarafından yayımlanan ve model kartına göre Qwen üç nokta beşin üzerine eğitilen Qwen üç nokta sekiz damıtma modeli oldu.
Yaklaşık iki milyar parametrelik bu model, kancada bahsettiğimiz modeldir: temel bilgileri istediğimiz kolay testimizde iki yüz faturanın yüz yirmi beşinde bilgileri doğru buldu, ancak doğru okuduğu yüz yirmi beş cevabın hepsini kod işaretlerinin arasına koydu.
Katı puanlamamızda bu cevaplar geçmediği için tabloda sıfır görüyorsunuz; fakat bu sıfır suni bir değerdir, çünkü ortada bir okuma hatası değil, bir paketleme hatası vardır.
Özel test videosunda test motorumuz bu modele göre ayarlandığında bu paketleme kaynaklı sıfırı görmeyeceğiz ve modelin gerçekte nerede durduğunu ölçeceğiz.
Dakikada elli beş fatura okuyarak hızda grubun ortasında yer alan model, bir belgedeki tüm bilgileri istediğimiz zor testte ise paketlemeyi bir kenara bıraktığımız esnek okumada iki yüz faturanın yalnız yirmi dokuzunu doğru çıkarabildi.

[PARAGRAPH:minicpm5_2b]
İkinci modelimiz OpenBMB'nin iki buçuk milyar parametrelik modeli MiniCPM beş oldu.
Ortak testin en büyüğü olan bu model, kolay testimizde iki yüz faturanın yüz doksan sekizini doğru okuyarak yüzde doksan dokuz başarıya ulaştı.
Kaçırdığı yalnız iki faturada da cevabın biçimi bozulmadı, hatanın tamamı değer hatasıydı ve bir faturayı bir saniyenin altında bitirerek dakikada altmış altı faturayla grubun en hızlısı oldu.
Asıl büyük haber ise ikinci kademeden geldi: faturanın tamamını istediğimiz zor testte iki yüz faturanın yüz elli birini eksiksiz çıkararak yüzde yetmiş beş başarıya ulaştı.
Önceki iki gruptaki yedi model arasında en yüksek zor test sonucu on iki doğruydu; MiniCPM beşin büyük modeli yüz elli bir doğruyla tam okumada yüzde yetmişin üstüne çıkan ilk model oldu.

[PARAGRAPH:qwen35_2b]
Üçüncü yarışmacımız Qwen ailesinden Qwen üç nokta beş modeli.
Boyutu iki milyarın biraz altında olan bu model normalde görüntü de okuyabiliyor, ancak ortak testte bütün modellere eşit koşul sağlamak adına ona da yalnız metin verdik.
Model kolay testimizde iki yüz faturanın yüz doksan ikisini doğru okuyarak yüzde doksan altı başarıya ulaştı ve sekiz faturadaki hatasının tamamı değerden kaynaklandı.
Tam okuma istediğimiz zor testte ise iki yüz faturanın seksen sekizini eksiksiz çıkararak yüzde kırk dörtte, yani saf yazılımın gerisinde kaldı.
Cevabının biçimi iki kademede de bozulmayan model, dakikada elli faturayla bu grubun en yavaşı oldu.

[PARAGRAPH:temel_ve_damitma]
Şimdi kancadaki ikinci soruya dönelim: aynı temel modelden gelen iki model neden bu kadar farklı sonuç verdi?
Temel model Qwen üç nokta beş kolay testte yüz doksan iki faturayı doğru okurken, onun üzerine eğitilen damıtma modeli paketleme hatasını bir kenara bıraktığımız esnek okumada bile yüz yirmi beş faturada kaldı ve aralarında altmış yedi faturalık fark oluştu.
Zor testte de temel model seksen sekiz doğru çıkarırken damıtma modeli esnek okumada yirmi dokuz doğruda kaldı.
Yani bu test düzeninde damıtma işlemi yalnız paketlemeyi bozmakla kalmadı, okumada da geriye götürdü.
Ancak adil olmak adına şunu da söylememiz gerekir: model kartı bu modelin her cevaba düşünerek başladığını belirtiyor, biz ise ortak testte bütün modellerde düşünce kipini kapatıyoruz.
Bu kural modelin aleyhine çalışmış olabilir; özel test videosunda düşünce kipini açarak da deneyeceğiz.

[PARAGRAPH:taban_esleme]
Burada durup önceki videolarda sorduğumuz soruya tekrar baktık: model ile saf yazılım aynı faturalarda mı takılıyor?
Kolay testte tablo ilk kez bu kadar açık: MiniCPM beşin doğru okuyup saf yazılımın kaçırdığı elli sekiz fatura varken, saf yazılımın okuyup MiniCPM beşin kaçırdığı yalnız iki fatura var.
Qwen üç nokta beşte de yalnız modelin okuduğu elli yedi faturaya karşılık yalnız saf yazılımın okuduğu fatura sayısı yedidir.
İki model de temel okumada saf yazılımı istatistik olarak çok güçlü biçimde geride bıraktı.
Zor testte ise durum değişiyor: MiniCPM beş, yüz elli bir doğruyla saf yazılımın yüz kırk iki doğrusunun üstünde görünse de, yalnız modelin okuduğu kırk dört faturaya karşılık yalnız saf yazılımın okuduğu otuz beş fatura var ve aradaki fark istatistik sınamamızdan geçmiyor.
Yani tam okumada bu model, kurallarla çalışan saf yazılımımızla ilk kez başa baş noktaya geldi; aynı bölgede duruyorlar ama yine aynı faturalarda değil.

[VOICE:NARRATOR] [PARAGRAPH:gurultu_neden]
Tam olarak ey ay modellerinin yıldızlaştığı noktadayız.
Çünkü temiz metinle yapılan testlerde saf yazılımın aldığı yüzde yetmiş bir oranındaki değer, gürültülü metin söz konusu olduğunda, yani tarama makinesinden geçmiş gerçek hayat senaryoları masamıza geldiğinde, kabul edilemeyecek seviyelere geriliyordu.
Tanıtım videomuzda sorduğumuz "aradaki boşluğu küçük bir model doldurabilir mi?" sorusuna ilk iki gruptan sonra en büyük modellerimizin ne cevap vereceğini şimdi göreceğiz.

[PARAGRAPH:gurultu_kural]
Faturayı bozarken aynı kuralı koruduk.
Birbirine benzeyen karakterleri birbiriyle değiştirdik: sıfır ile büyük O, bir ile küçük el ya da büyük ı, beş ile es harfi; bazı boşlukları da bozduk.
Bir rakamı başka bir rakama ise hiçbir zaman çevirmedik.
Öyle yapsaydık faturadaki bilgi yok olurdu ve doğru cevabı ne model ne de bir insan bulabilirdi.
Bilgiyi silmedik, yalnız gizledik; her faturanın doğru cevabı değişmeden duruyor.
Sonra aynı iki yüz faturanın bozulmuş hâllerini üç modele ve saf yazılıma okuttuk.

[PARAGRAPH:gurultu_taban]
Saf yazılımı tekrardan ele alalım.
Temiz iki yüz belgenin yüz kırk ikisini okurken, metin gürültülü olduğunda birinci kademede iki yüz faturanın yalnız elli beşine tutunabildi.
Kurallarla çalışan bir yazılım aradığı kalıbı bulamayınca durur; sıfırın yerinde bir O harfi gördüğü anda o faturayı kaçırıyor.

[PARAGRAPH:gurultu_modeller_i]
Modelleri gürültülü teste tabi tuttuk ve çok çarpıcı bir tabloyla karşılaştık: Qwen üç nokta beş modeli iki yüz gürültülü faturanın yüz kırk dördünü, MiniCPM beş ise yüz kırk üçünü doğru okudu.
Yani her iki model de bozulmuş faturalarda bile yüzde yetmişin üzerinde kalarak saf yazılımın elli beş doğrusunun iki katından fazlasına ulaştı.
Burada sayısal bir hız karşılaştırması vermiyoruz; temiz ve gürültülü metnin girdi verisi farklı olduğundan ve ayrı günlerde koşulduğundan böyle bir kıyas yanlış anlaşılabilir.
Teste giren belgeleri teker teker kontrol ettiğimizde, Qwen üç nokta beşin doğru okuyup saf yazılımın kaçırdığı doksan altı belge varken, tam tersi durumda yalnız yedi belge var.
MiniCPM beşte ise yalnız modelin okuduğu doksan iki belgeye karşılık yalnız saf yazılımın okuduğu dört belge çıktı.
Böylece iki milyar parametre sınıfındaki bu iki model, gürültülü metinde saf yazılımın açığını yalnız kapatmakla kalmadı, tabloyu tamamen tersine çevirdi.

[PARAGRAPH:gurultu_distill_ve_onceki]
Damıtma modeli Qwen üç nokta sekiz ise temiz metindeki alışkanlığını burada da sürdürdü ve cevaplarını kod işaretlerinin içine koyduğu için katı puanlamada sıfırda kaldı; ancak paketleme hatasını temizlediğimiz esnek okumada doksan sekiz doğruya ulaşarak saf yazılımın elli beş doğrusunu geride bıraktı.
İlk iki grubun gürültülü sonuçlarıyla birlikte baktığımızda, ikinci gruptaki el-ef-em iki nokta beşin yüz üç doğrusu şimdiye kadarki en yüksek skordu; bu gruptaki iki modelimiz yüz kırk üç ve yüz kırk dört doğruyla en yüksek gürültülü metin skorunu açık farkla yukarı taşıdı.

[PARAGRAPH:gurultu_ii]
Testimizin en zor kısmı olan gürültülü ve tüm içerik okumasında ise önceki iki gruptaki yedi modelin hiçbiri ilk otuz faturada tek bir doğru bile çıkaramamıştı.
Bu grupta ilk kez bu duvar yıkıldı ve modeller iki yüz faturanın sonuna kadar yarıştı.
MiniCPM beş modeli iki yüz gürültülü faturanın otuz beşini, Qwen üç nokta beş ise otuz birini kalemleriyle birlikte eksiksiz çıkardı; damıtma modeli ise esnek okumada on doğruda kaldı.
Saf yazılımın iki yüz faturada yalnız altı doğru çıkarabildiği bu en zorlu testte, temiz metinde saf yazılımla başa baş duran MiniCPM beş, gürültü devreye girdiğinde yalnız modelin okuduğu otuz iki faturaya karşılık yalnız yazılımın okuduğu üç faturayla saf yazılımı açık biçimde geride bıraktı.
Yine de iki yüz faturada otuz beş doğru, gürültülü tam okuma işinin bu boyuttaki modeller için hâlâ zorlu bir sınav olduğunu gösteriyor.

[VOICE:NARRATOR] [PARAGRAPH:coklu_kur]
Sonra bir ofisin asıl sorusuna geçtik: aynı anda birden çok fatura gelirse ne oluyor?
Aynı anda işlenen fatura sayısını sekizde tuttuk ve bu yükü üç farklı biçimde dağıttık.
Faturaları ya tek bir isteğin içine koyduk, ya tek bir ajana aynı anda gönderdik, ya da modelin ayrı ajanlarına dağıttık.

[PARAGRAPH:coklu_sonuc]
Önceki iki grupta sekiz faturayı tek bir isteğin içine koyduğumuzda doğruluk çöküyordu ve en iyi sonuç iki yüz faturada sekiz doğruydu; bu grupta ise temel bilgileri okurken doğruluk ilk kez çökmedi.
MiniCPM beş sekiz faturayı tek bir istekte aldığında iki yüz faturanın iki yüzünü de doğru okudu; Qwen üç nokta beş de bu düzende yüz doksan bir doğruyla yerinde kaldı.
Tam okumada ise tek pakette sekiz fatura yine bedel çıkardı; MiniCPM beş modeli yüz kırk iki doğruya hafif gerilerken, Qwen üç nokta beşte doğru sayısı seksen sekizden altmış bire düştü.
Modelin sekiz ayrı ajanını yan yana çalıştırdığımızda ise doğruluk yine korundu ve hız yaklaşık iki katına çıktı.
Bir de aile huyu gördük: ilk gruptaki küçük kardeşi gibi, MiniCPM beşin büyük modeli de tek bir ajanına aynı anda sekiz iş verdiğimizde hız kazanmıyor.

[VOICE:NARRATOR] [PARAGRAPH:sonuc]
Üçüncü grubun sonuçlarını bir arada toplayalım.
Temiz metinde temel bilgileri okuma işinde MiniCPM beş modeli yüz doksan sekiz, Qwen üç nokta beş ise yüz doksan iki doğruyla en üst kademeye çıktı ve saf yazılımın açıkça önüne geçti.
Damıtma modelinin sıfırı ise paketleme kaynaklıdır; esnek okumada yüz yirmi beş doğruya ulaşıyor ve özel test videosunda yeniden ölçülecek.
Faturanın tamamını okuma işinde MiniCPM beş modeli yüz elli bir doğruyla yüzde yetmişin üstüne çıkan ilk model oldu, ancak temiz metinde saf yazılımla aynı bölgede duruyor.
Faturayı bozduğumuzda saf yazılım elli beşe sarsılırken Qwen üç nokta beş modeli yüz kırk dört, MiniCPM beş ise yüz kırk üç doğruyla saf yazılımın iki katından fazlasına ulaştı; zor testin gürültülü okumasında da otuz bir ve otuz beş doğruyla sıfır duvarını aşan ilk modeller oldular.
Çoklu testte ise önceki grupların dersi değişti: bu boyuttaki iki model sekiz faturayı tek istekte aldığında da temel bilgilerde doğruluğunu korudu; ayrı ajanlar ise yine doğruluğu koruyup hızı yaklaşık iki katına çıkardı.
Bu sonuçlar bu test sisteminde, bu verilerle ve bu çalışma şekliyle bu modellerden aldığımız verimi gösteriyor; modellerin genel yeteneği hakkında bir hüküm değil ve modellerden aldığımız nihai en iyi skorlar bunlar değil.
Her modeli tek tek ele aldığımız ve maksimum seviyede zorladığımız özel testlerde bu modelleri yeniden göreceğiz.

[VOICE:CLOSER] [PARAGRAPH:degerlendirme]
İki videodur faturanın tamamını okuma işinin bu boyuttaki modellerin üstünde olduğunu söylüyorduk; bu grupta o cümleyi geri almam gerekti ve bunu memnuniyetle yapıyorum.
Ama temiz faturada saf yazılımımızın da tam okuma işinde aynı yerde durduğunu görmek bana önemli bir şey hatırlattı: temiz bir belgede asıl mesele modelin okuyup okumadığı değil, kurallarla çalışan yazılımın yetmediği yerde modelin ne yaptığıdır.
Nitekim faturayı bozduğumuz anda bu grubun iki modeli yalnız ayakta kalmadı, bozulmuş faturada bile temiz faturadaki saf yazılım kadar doğru çıkardı ve tanıtım videosunda sorduğumuz soruya en güçlü cevabı verdi.
Damıtma modelinin durumu ise bence bu serinin en öğretici sahnelerinden biri; bir modeli daha akıllı yapmaya çalışırken temel bir alışkanlığını, yani cevabı istenen kalıpta teslim etme becerisini kaybettirebiliyorsunuz.
Bu modele haksızlık etmemek için özel testte onu kendi istediği şekilde, düşünce kipini açarak da deneyeceğiz.
Çoklu testte beni en çok sevindiren haber de şu oldu: önceki gruplarda tek istekte sekiz fatura verdiğimizde şaşıran modellerin aksine, bu boyuttaki iki modelimiz sekiz faturayı tek pakette aldığında da temel bilgileri okurken teklemedi ve bu bir ofis uygulaması için gerçekten işe yarar bir haber.

[VOICE:NARRATOR] [PARAGRAPH:siradaki]
Ortak test sürecimizi tamamladık.
Bu süreçte duyurulan bir nokta yedi milyar parametrelik el-ef-em üç modelini de tek başına koşturduk ve sonuçlarını veri havuzuna dahil ettik.
Gelecek videomuzda on bir modelin performansını genel değerlendirmeye alacağız ve özel test süreci için ön bilgiler vereceğiz.
Takipte kalın.
