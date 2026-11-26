# 1.1.1.4 — Fatura ortak testi, genel değerlendirme (11 model) · Türkçe transkript

Satır = cümle. Sesler: `[VOICE:HOOK]` kanca, `[VOICE:NARRATOR]` anlatıcı, `[VOICE:CLOSER]` kapanış. 188 cümle. Sayı, harf ve sürümler seslendirme için okunuşuyla yazılmıştır. Türkçe izleme altyazısının kaynağı budur.

[VOICE:HOOK] [PARAGRAPH:kanca]
Ortak test arenamızda üç grup boyunca on küçük modeli sınadık.
Ardından ara videomuzda LFM üç modelini de aynı iki yüz faturayla koşturduk.
Şimdi bu on bir modelin temiz ve bozulmuş metinlerdeki karnesini tek masaya yatırma zamanı.
Temiz metnin kolay testinde on bir modelden beşi saf yazılımı geride bıraktı.
Faturanın tamamını okuma işinde ise yalnız bir model saf yazılımı yakalayabiliyor.
Peki faturaları bozduğumuzda ne değişti?
Saf yazılım elli beş doğruya gerilerken sekiz modelimiz onun üstüne çıktı.
Üstelik hız ve doğruluk tablosunun iki uç köşesini de aynı aileden iki model tutar.
Ortak test serimizin bu genel değerlendirme videosunda on bir modeli ilk kez yan yana koyuyoruz.
Hangi modelin nerede parladığını, hangisinin nerede takıldığını ve özel testlerde nasıl ilerleyeceğimizi birlikte görelim.
Başlıyoruz!

[VOICE:NARRATOR] [PARAGRAPH:turnusol]
Kanalımıza doğrudan bir test videosundan, belki bir model adını aratarak gelenler için baştan bir şey söyleyelim: ortak test bir turnusol kâğıdı gibi çalışıyor.
Bütün modellere aynı istemi, aynı kuralı ve aynı cevap biçimini veriyoruz; amacımız bir modeli mahkûm etmek değil, hangi modelin nerede takıldığını ve takılmanın sebebinin model mi, yoksa bizim kurduğumuz paket mi olduğunu ayırmak.
Bu yüzden bazı düşük puanlar modelin okuma becerisinden değil, cevabın bizim beklediğimiz biçimde paketlenmemesinden geliyor; bunları gördüğümüz yerde tek tek işaretliyoruz.
Ortak testte takılan modeller, sonraki özel test videolarında, test motorumuz o modele göre ayarlanarak yeniden sınanacak.

[PARAGRAPH:hesap]
Önce bu değerlendirmenin hesabını hatırlatalım ki on bir modelin sonucunu aynı teraziyle okuyabilelim.
Üç ortak test grubunda toplam on modeli sınamıştık.
İlk grupta dört, sonraki iki grupta ise üçer model yarıştı.
Üçüncü gruptan sonra yayımlanan LFM üç modelini de ara videomuzda aynı motorla koşturduk.
Böylece on bir modelin tamamı birebir aynı iki yüz sentetik faturayı görür.
Hepsine aynı istemi verdik ve hepsini iki kademede ölçtük.
Birinci kademede faturanın numara, tarih, satıcı, vergi ve toplamdan oluşan beş temel bilgisini soruyoruz.
İkinci kademede ise kalemleriyle birlikte faturanın tamamı istenir.

[PARAGRAPH:puan]
İki farklı puanlama sistemi kullanıyoruz.
İlki katı sistem.
Doğru cevabı belirli bir şekil şartı ile talep ederiz.
Bir modeli baz alan uygulama çalışırken sorun çıkmaması için modellerin bu şekil şartına bağlı kalması gerekir.
İkincisi ise şekil şartına takılmadan doğru içerik kontrolü yaptığımız esnek sistemdir.
Bu iki farklı okuma, model yetenekleri ve modele gereken yazılım desteği hakkında kıymetli bilgiler getiriyor.
Karşılaştırma terazimizin diğer kefesinde hiç model kullanmayan, kurallarla çalışan saf yazılım var.
Saf yazılım iki yüz temiz faturada yüz kırk iki doğru çıkardı.
Her iki kademede de aynı yerde durur.
Bozulmuş faturalarda ise kolay testte elli beş, zor testte yalnız altı doğruya ulaşabildi.

[PARAGRAPH:ortam]
Test süreci Asus ProArt bilgisayarımızda, cihaz şarjdayken ve tüm ayarların maksimumda tutulduğu manuel mod seçiliyken yapıldı.
Üç ortak test grubunun temiz metin koşusu toplamda yaklaşık on iki saat sürer.
Ardından modelleri aynı gürültülü fatura kümesinde yeniden koşturduk.
Üç gruptan sonra çıkan LFM üç modeli de hem temiz hem gürültülü faturalarla aynı ortamda sınanmıştır.
Farklı günlerde yapılan koşular arasında güç ayarının hızı etkileyip etkilemediğini kontrol deneyiyle ölçtük.
Hiçbir fark olmadığını doğruladığımız için on bir modelin temiz metin hız verilerini doğrudan yan yana kıyaslamak mümkündür.

[VOICE:NARRATOR] [PARAGRAPH:genel_bakis]
Masamızda on bir küçük model var.
Birinci gruptan MiniCPM beşin küçük modeli, Gemma üç, Llama üç nokta iki ve SmolLM iki yer alıyor.
İkinci grupta LFM iki, LFM iki nokta beş ve Qwen üç bulunur.
Üçüncü gruptan Qwen üç nokta sekiz damıtma modeli, MiniCPM beşin büyük modeli ve Qwen üç nokta beş geldi.
Ara videomuzda sınadığımız LFM üç modeli de tabloyu on birinci satır olarak tamamlar.
Şimdi bu on bir modelin karne tablosunu temel sorularımız üzerinden adım adım açalım.

[PARAGRAPH:temiz_kolay]
İlk sorumuz şu: temiz bir faturada beş temel bilgiyi kim okuyor?
Tablo net.
Kolay testte on bir modelden beşi öne çıktı.
Bunlar hem yüzde yetmiş eşiğini hem de saf yazılımın yüz kırk iki doğrusunu geride bıraktı.
Listenin zirvesinde yüz doksan sekiz doğruyla MiniCPM beşin büyük modeli durur.
Hemen arkasından yüz doksan iki doğruyla Qwen üç nokta beş geliyor ve ikisi de mavi kademeye çıkıyor.
Onları yüz altmış bir doğruyla LFM iki nokta beş ve yüz elli altı doğruyla LFM üç izler.
Eşiği geçen beşinci modelimiz ise yüz kırk yedi doğruyla MiniCPM beşin küçük modeli oldu.
Saf yazılımın altında yüz yirmi yedi doğruyla SmolLM iki ve doksan dokuz doğruyla Qwen üç sıralanıyor.
LFM iki modeli yetmiş yedi doğruda kalırken, tablonun en altında üç sıfır görürüz.
Bu üç sıfırın sahipleri Gemma üç, Qwen üç nokta sekiz damıtma modeli ve Llama üç nokta ikidir.

[PARAGRAPH:paketleme]
İkinci sorumuz: bu üç sıfırın üçü de aynı şeyi mi söylüyor?
Hayır, söylemiyor.
Katı puan ile esnek puanı yan yana koyduğumuzda öğretici bir gerçek ortaya çıkar.
Üç sıfırın üçü de modelden değil, paket ya da şemadan kaynaklanıyor ve bu modellere okuyamadı denmez.
Gemma üç modeli esnek okumada yüz kırk faturayı, damıtma modeli ise yüz yirmi beş faturayı doğru okudu.
Ancak her ikisi de cevabı kod işaretlerinin içine koyduğu için katı puanlamada sıfır alır.
Llama üç nokta iki ise başlıkları doğru yazsa da sayıları metin olarak yazıyor ve şema kuralına takılıyor.
Qwen üç modelinde sekiz faturada küçük bir paketleme kaybı mevcut.
LFM üç modelinde ise katı ve esnek puan yüz elli altıda birebir aynı kalır.
Onun kaçırdığı kırk dört faturanın otuz altısı paketlemeden değil, tarihi kendi açtığı ek bir alana yazmasından kaynaklanıyor.
Paketleme ve şemaya takılan bu modeller özel test videolarında, motorumuz onlara göre ayarlanarak yeniden ölçülecek.

[PARAGRAPH:boyut_surum_egitim]
Üçüncü sorumuz kısa: boy mu, sürüm mü, yoksa eğitim mi belirleyici?
On bir modelin tamamına baktığımızda boy ile puan arasındaki sıra ilişkisi yalnız zayıf bir ipucu verir.
Değişkenleri tek tek sabitlediğimiz üç kontrollü karşılaştırma ise asıl resmi gösteriyor.
İlk olarak boyuta baktığımızda, MiniCPM beş ailesinde küçük modelden büyüğe geçince skor yüz kırk yediden yüz doksan sekize çıktı.
İkinci olarak aynı boydaki LFM iki modelinden LFM iki nokta beşe geçtiğimizde skor yetmiş yediden yüz altmış bire sıçrar.
Üçüncü olarak eğitime baktığımızda, Qwen üç nokta beşin yüz doksan iki doğrusu, üzerine eğitilen damıtma modelinde katı okumada sıfıra düşüyor.
Paketi bir kenara bıraktığımız esnek okumada bile damıtma modelinin skoru yüz yirmi beşe geriledi.
Aynı ailenin üçüncü sürümü olan LFM üç ise kolay testte yüz elli altı doğruyla önceki sürümden anlamlı biçimde ayrışmaz.
Ancak zor testte skoru on ikiden seksen beşe taşıyor.
Zor test sınaması sonuç görüldükten sonra eklendiği için bu farkı hüküm değil, bulgu olarak kaydederiz.
Sonuç cümlemiz net: boy yardımcıdır, ancak sürüm ve eğitim en az boy kadar belirleyici rol oynar.

[PARAGRAPH:temiz_zor]
Dördüncü sorumuz: faturanın tamamını kalemleriyle birlikte kim okuyabiliyor?
Sınav burada ağırlaşıyor.
Zor teste geçtiğimizde tablo sertleşir ve yüzde yetmiş eşiğini tek model geçer.
MiniCPM beşin büyük modeli yüz elli bir doğru çıkarırken, saf yazılım yüz kırk iki doğru çıkardı.
İkisi arasındaki fark istatistik sınamasından geçmiyor; yani en iyi modelimizle saf yazılım başa baş durumda.
Onların ardından Qwen üç nokta beş modeli seksen sekiz, LFM üç ise seksen beş doğruya ulaşır.
LFM iki nokta beş on iki doğru, Qwen üç ise beş doğru çıkarabildi.
SmolLM iki modeli dört doğruda kaldı.
Diğer beş model ise sıfır çekiyor.
Yani temiz faturanın tamamını okuma işinde, bu boydaki en iyi modelimiz saf yazılımla aynı bölgede yer alır.

[PARAGRAPH:taban_eslesme]
Beşinci sorumuzda kolay testte her model için faturaları saf yazılımla tek tek eşleştirdik.
Farklar çarpıcı.
Saf yazılımı geçen beş modelimiz vardı; ancak bunların yalnız üçünde fark istatistik sınamasından geçer.
Bu üç model MiniCPM beşin büyük modeli, Qwen üç nokta beş ve LFM iki nokta beştir.
Büyük MiniCPM beşte yalnız modelin çözdüğü elli sekiz faturaya karşılık yalnız yazılımın çözdüğü iki fatura çıktı.
Qwen üç nokta beşte ise bu eşleşme elli yediye karşılık yedi faturadır.
LFM iki nokta beş modelinde de kırk dörde karşılık yirmi beş fatura görürüz.
Buna karşılık LFM üç modelinde ve MiniCPM beşin küçük modelinde saf yazılımla fark istatistik sınamasından geçmiyor.
LFM üç modeli kırk dokuza otuz beş eşleşmede kaldı.
Küçük MiniCPM beş modeli ise kırk bire otuz altı eşleşme verdi.

[VOICE:NARRATOR] [PARAGRAPH:gurultu_neden_ve_taban]
Şimdi tanıtım videomuzdan beri peşinde olduğumuz asıl soruya, yani gürültülü metin testine gelelim.
Asıl sınav burasıdır.
Tarama makinesinden geçen faturalarda sıfır ile büyük O ya da beş ile es harfi birbirine karışır.
Bilgiyi yok etmeyip yalnız gizleyerek bozduğumuz aynı iki yüz faturayı on bir modele ve saf yazılıma tekrar okuttuk.
Gürültüde saf yazılım kolay testte yüz kırk ikiden elli beşe düşüyor.
Saf yazılımın kaybı yüzde altmış bir oldu.
Modellerin kaybı ise yüzde yirmi beş ile otuz sekiz arasında kalır.
Yani gürültü, kurallarla çalışan saf yazılıma modellerinkinin yaklaşık iki katı zarar verdi.

[PARAGRAPH:gurultu_kolay]
Gürültülü kolay testte on bir modelden sekizi saf yazılımın üstüne çıkar.
Eşli sınama yapılan yedi modelin beşinde bu fark istatistiksel olarak anlamlıdır.
LFM üç de saf yazılımın üstünde; ancak onda eşli sınama yapılmadığı için bu farka anlamlı demiyoruz.
Gürültüde zirveyi iki model paylaşıyor.
Qwen üç nokta beş modeli yüz kırk dört, MiniCPM beşin büyük modeli ise yüz kırk üç doğru çıkardı.
Her ikisi de saf yazılımın iki buçuk katından fazlasına ulaşır.
Onları yüz üç doğruyla LFM iki nokta beş ve yüz iki doğruyla LFM üç izliyor.
Küçük MiniCPM beş ile SmolLM iki ise doksan birer doğru çıkardı.
Ardından Qwen üç altmış sekiz ve LFM iki elli altı doğruyla saf yazılımın üstünde yer alır.
Üstelik çok net bir örüntü gördük: gürültü her modeli aşağı çekti ama sırayı neredeyse hiç bozmadı.

[PARAGRAPH:gurultu_paket_ve_zor]
Gürültülü kolay testte katı puanı sıfır olan modellerde de tablo temiz metinle aynıdır.
Esnek okumada Gemma üç modeli yüz üç, damıtma modeli ise doksan sekiz doğruyla saf yazılımı açık farkla geçti.
Gürültülü zor teste geçtiğimizde ise üç ortak test grubu boyunca yalnız iki model doğru verebilmişti.
MiniCPM beşin büyük modeli otuz beş, Qwen üç nokta beş ise otuz bir faturayı eksiksiz okur.
Üç ortak test grubundan sonra koşulan LFM üç modeli ise on altı doğru çıkardı.
Saf yazılım bu zor sınavda yalnız altı doğruda kalıyor.
Böylece gürültülü zor testte doğru verebilen toplam üç modelimiz oldu.
Damıtma modeli iki yüz faturanın tamamını koştu ama tek doğru çıkaramadı.
Geri kalan yedi model ise ilk otuz faturada tek doğru veremedi.
Erken durma kuralımız gereği onlara doğrudan sıfır demiyoruz.
Tabloya ilk otuzda sıfır olarak kaydederiz.

[VOICE:NARRATOR] [PARAGRAPH:hiz_dogruluk]
Altıncı sorumuz hız konusu: yeterince doğru okuyan modellerin en hızlısı hangisi?
Cevap tek ailede.
On bir modelin hız ve doğruluk verilerini aynı düzleme koyduğumuzda, hız–doğruluk sınırını iki model çizer.
Bu iki model, eşiğin üstündeki en hızlı model olan küçük MiniCPM beş ve en doğru model olan büyük MiniCPM beştir.
Küçük MiniCPM beş modeli dakikada yaklaşık yüz altmış beş fatura okuyarak yüz kırk yedi doğruya ulaştı.
Büyük MiniCPM beş ise dakikada altmış altı faturayla yüz doksan sekiz doğru çıkarır.
Yeni eklenen LFM üç modeli dakikada yaklaşık altmış fatura ve yüz elli altı doğruyla büyük MiniCPM beşin gerisinde kalıyor.
Diğer dokuz modelin tamamı bu iki modelin çizdiği sınırın altındadır.
Üstelik ortak testin en büyük modeli olan büyük MiniCPM beş, kendisinden küçük yedi modelden daha hızlı çalıştı.

[PARAGRAPH:coklu]
Yedinci sorumuz, aynı anda sekiz fatura geldiğinde ne olduğu.
Tablo ikiye ayrılıyor.
Modelin sekiz ayrı kopyasını yan yana çalıştırmak on bir modelde de doğruluğu korur.
Bu düzende hız en az bir nokta üç katına çıktı.
En yüksek hız kazancı ise iki nokta dört kat oldu.
Buna karşılık tek istekte sekiz fatura göndermek modelleri üç sınıfa ayırır.
Üçüncü gruba kadar toplu istekte beş model çökmüştü.
Oysa aynı modeller aynı faturaları tek tek verince okuyabiliyor.
İlk kez üçüncü grupta iki model toplu isteği korudu.
Büyük MiniCPM beş modeli iki yüz, Qwen üç nokta beş ise yüz doksan bir doğru çıkardı.
Üç ortak test grubundan sonra koşulan LFM üç modeli ise farklı bir davranış gösterir.
Bu model yüz elli altıdan yüz kırka gerileyerek kısmen düştü.

[VOICE:NARRATOR] [PARAGRAPH:ozel_test_secimi]
Peki bundan sonraki özel test videolarına kim gidiyor?
Özel teste geçişte hiçbir eleme yok; on bir modelin hepsi özel teste gider.
Ortak testteki otuz faturalık erken durma kuralı uygulanmadan özel testte testin tamamı koşuluyor.
Ortak testte ilerlediğimiz sırayla gideceğiz ve özel testte ilk modelimiz Gemma üç olacak.
Ortak test bir turnusol kâğıdıydı ve her modele aynı motoru vermiştik.
Özel test ise bir modelden en yüksek verimin nasıl alındığını zorlaştırılmış sentetik ve gerçek faturalarla ölçtüğümüz nihai sınavdır.
Özel test videolarında motorumuzu her modelin kendi huyuna göre ayarlayacağız: kod işaretlerini temizleyecek, gerektiğinde düşünce kipini açacak ve şema uyumsuzluklarını çözeceğiz.

[PARAGRAPH:ozel_test_kurulum]
Özel testte her modeli dört kurulumda sınıyoruz ve yazılım desteği her kurulumda ayrıca yer alır.
Birinci kurulumda yalnız model, arşivin hazır metniyle çalışıyor.
İkinci kurulumda model ile OCR birlikte çalışır ve sayfa görüntüsünü OCR okur.
Üçüncü kurulumda görsel-dil modeli, yani VL okuyucu rolünde görüntüyü doğrudan okuyor.
Dördüncü kurulumda ise OCR ve VL birlikte görev alır; OCR okur, VL ikinci göz olarak onu sınar.
Özel testin başarı ölçüsü ise doğru ya da işaretli ilkesidir; yani sistem emin olmadığı faturayı insana ayırıyor.
Buradaki başlık ölçümüz, yanlış olduğu hâlde doğru gibi teslim edilen sessiz hata oranıdır.
Her özel test videosu iki parça hâlinde yayınlanacak: ilk parçada yalnız model ve yazılımını, ikinci parçada ise okuyucuları ve maliyet düzenini göreceğiz.

[PARAGRAPH:sonuc]
Ortak test serimizin genel tablosunu topladığımızda sonuçlarımız net.
Temiz kolay testte on bir modelden beşi saf yazılımı geçti.
Bu beş modelin üçünde fark istatistiksel olarak anlamlıdır.
Zor testte ise yalnız büyük MiniCPM beş eşiği geçerek saf yazılımla başa baş kaldı.
Bozulmuş faturaların kolay testinde saf yazılım elli beşe düşerken sekiz model onun üstüne çıkar.
Gürültülü zor testte ise yalnız üç model doğru çıkarabildi.
Hız ve doğruluk sınırını MiniCPM ailesinin iki modeli çizerken, ayrı kopyalar on bir modelde de güvenli çalışıyor.
Serimizin ortak kapsam cümlesini burada da vurgulayalım: bu sonuçlar bu test sisteminde, bu verilerle ve bu çalışma şekliyle alınan verimi gösterir; modellerin genel yeteneği hakkında hüküm değildir.
Faturalarımız sentetik ve İngilizcedir; her test tek koşum olarak yapılmıştır.

[VOICE:CLOSER] [PARAGRAPH:degerlendirme]
Bu on bir modeli aynı masaya koymadan önce, büyük modelin her işte küçükleri geçeceğini düşünmek kolaydı.
Yanılmışız.
Ancak ölçümlerimiz bize tablonun çok daha zengin olduğunu gösterir.
Beni en çok etkileyen nokta, aynı boydaki iki sürüm arasındaki farkın bazen boy farkından bile büyük çıkması oldu.
LFM ailesinin üçüncü sürümünde kolay test önceki sürümle başa baş kalırken zor testin birden açılması da çok öğreticiydi.
Aynı aileden iki MiniCPM modelinin hem en hızlı hem de en doğru köşeyi tutması dikkat çekici bir bulgudur.
Saf yazılımımızın temiz faturada en iyi modelle başa baş çıkması, faturayı bozduğumuz anda ise sekiz modelin gerisine düşmesi bu test düzeninde yerel modellerin değerini gösterdi.
Tablonun altındaki üç sıfıra gelince; cevapların içine tek tek bakmasaydık o modelleri başarısız sayıp geçecektik.
Oysa üçünün de takıldığı yer okuma değil, paketleme ya da şemadır.
İşte bu yüzden hiçbir modeli elemeden on birinin tamamını özel teste taşıyoruz.

[VOICE:NARRATOR] [PARAGRAPH:siradaki]
Ortak test defterini burada kapatırken önümüzdeki haftanın yayın takvimi de hazır.
Takvimimiz net.
Sıradaki videomuzda, yirmi üç Kasım Pazartesi, New York saatiyle on yedi otuzda, özel testte kullanacağımız görsel-dil modellerinin tanıtımını izleyeceğiz.
Yirmi altı Kasım Perşembe, yine on yedi otuzda ise ilk özel test videomuz olan Gemma üç modelinin birinci parçası yayında olacak.
Her iki yayınımız da New York saatiyle on yedide başlıyor.
Takipte kalın.
