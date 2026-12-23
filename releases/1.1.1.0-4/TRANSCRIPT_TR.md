# 1.1.1.0-4 — Ara video: MiniCPM-V 4.7 1B ve OCR · Türkçe transkript

Seslendirme sırasıyla metin. 80 satır. Sayı, harf ve sürümler seslendirme için okunuşuyla yazılmıştır. İngilizce seslendirme metni bu Türkçe metinden yazılmıştır.

[PARAGRAPH:kanca]
Küçük bir yapay zekâ faturanın resmine bakıp bilgiyi kendisi çıkaramaz.
Önce birinin o resmi metne çevirmesi gerekir.
Bu işi üç farklı araca yaptırdık ve aynı iki yüz altmış bir faturayı okuttuk.
Doğru çıkan fatura sayısı kırk üç ile altmış altı arasında değişti.
Yani faturayı metne çeviren aracın seçimi, sonucu baştan belirliyor.
Peki hangi araç daha iyi, ve sizin işinizde hangisini seçmelisiniz?

[PARAGRAPH:yontem_iki_adim]
Faturadan bilgi çıkarmak iki adımdan oluşur.
Birinci adımda bir araç faturanın resmini düz metne çevirir.
İkinci adımda küçük bir dil modeli bu metinden fatura numarasını, tarihi, toplam tutarı ve satıcının adını çıkarır.
Biz ikinci adımı sabit tuttuk ve yalnız birinci adımdaki aracı değiştirdik.

[PARAGRAPH:uc_arac]
Birinci adım için üç araç yarıştı.
İlki, arşivin faturayla birlikte verdiği hazır metin oluyor.
İkincisi bir o si ar modeli, yani yalnız yazı okumak için yapılmış bir model.
Üçüncüsü bir görsel okuma modeli, yani resmi bütün olarak anlamaya çalışan bir model.
Görsel okuma modeli bu videonun konusu olan mini si pi em vi dört nokta yedi.

[PARAGRAPH:skor]
Sonuç tek tabloda şöyle.
Hazır metinle küçük model kırk üç faturayı doğru çıkardı.
Görsel okuma modelinin metniyle bu sayı elli dokuza çıkıyor.
O si ar modelinin metniyle ise altmış altıya ulaşıyor.
İki yüz faturalık ikinci bir kümede de sıra değişmiyor.
Kısacası görsel okuma modeli hazır metinden iyi, o si ar modelinden geri.

[PARAGRAPH:ders_ocr]
İlk ders şu: faturadan metin çıkaracaksanız işe bir o si ar modeliyle başlayın.
Görsel okuma modeli hiçbir karşılaştırmada o si ar modelini anlamlı biçimde geçemedi.
Bir karşılaştırmada ise o si ar modeli açıkça önde duruyor.
İkinci kümede fark bir faturaya kadar daralıyor, ama yön aynı kalıyor.
Bizce nedeni şu olabilir: o si ar modeli yalnız yazıyı okumak için yapılmış, görsel okuma modeli ise resmin tamamını anlamaya çalışıyor.
Bunu ayrıca ölçmedik.

[PARAGRAPH:ders_ayar]
Görsel okuma modelini kullanacaksanız ayarı önemli.
Bu model resmi okurken onu sıkıştırıyor.
Varsayılan ayar resmi on altı kat sıkıştırıyor, diğer ayar yalnız dört kat.
Az sıkıştıran ayar altı karşılaştırmanın dördünde önde bitti.
Kalan ikisinde berabere, hiçbirinde geride değil.
Üstelik dosyası daha küçük ve yarıda kestiği sayfa daha az: on dörde karşı yirmi bir.

[PARAGRAPH:ders_ayar_neden]
Farkı tek bir faturada gözle görebiliyoruz.
Az sıkıştıran ayar telefon numarasının alan kodunu tam okudu.
Varsayılan ayar ise ilk rakamı düşürdü.
Bu tek bir örnek, genelleme değil.
Bizce az sıkıştırma küçük rakamları ve harfleri daha iyi koruyor.
Pratik ders basit: varsayılan ayarı olduğu gibi kabul etmeyin, kendi belgelerinizde iki ayarı da deneyin.

[PARAGRAPH:ikinci_kontrol_nedir]
En tehlikeli hata, yanlış olduğu hâlde doğru görünen faturadır.
Buna gizli hata diyoruz.
Gizli hatayı yakalamak için ikinci bir kontrol kurduk.
Aynı faturayı iki farklı metinden ayrı ayrı okuttuk.
İki cevap birbirini tutmazsa fatura bir insana gidiyor.

[PARAGRAPH:ikinci_kontrol_sonuc]
Burada beklenmedik bir şey var.
Tek başına okumada geride kalan varsayılan ayar, ikinci kontrol olarak daha iyi iş görüyor.
Altı karşılaştırmanın beşinde daha az gizli hata bıraktı.
Ana kümede gizli hata kırk altıdan otuz beşe iniyor.
Ama bedeli var: insana giden fatura yüz yetmiş dokuzdan yüz doksan üçe çıktı.
Bu, faturaların dörtte üçüne yakını demek.
Bizce varsayılan ayar daha çok farklı cevap ürettiği için daha çok faturayı insana gönderiyor, gizli hatayı da bu yüzden azaltıyor.

[PARAGRAPH:ikinci_kontrol_ders]
Bu sonuç her yerde tutmadı.
İkinci kümede aynı düzen gizli hatayı yirmi birden otuz dörde çıkardı.
Ders şu: ikinci kontrolü, gizli hatanın sizin için insan emeğinden pahalı olduğu işte kurun.
Hatanın pahalı olmadığı işte, faturaların çoğunu insana göndermek gereksiz yük olur.

[PARAGRAPH:modele_gore]
Bütün bunları üç farklı küçük modelle denedik.
Kazanç yalnız Gemma'da anlamlı.
Llama ve Qwen'de görsel okuma modeli hazır metne göre anlamlı bir fark yaratmıyor.
Bir şey daha gördük: görsel okuma modeli bazı faturaları düzeltirken bazılarını bozuyor.
Llama'da otuz faturayı düzeltti, yirmi yedisini bozdu.
Ders: bir sonucu kendi modelinize taşımadan önce, kendi modelinizle deneyin.

[PARAGRAPH:buyuk_modeller]
Daha büyük iki görsel okuma modeliyle de karşılaştırdık.
İkinci kümede küçük model ikisini de geçiyor.
Ana kümede ise ikisinin de gerisinde kaldı.
Yani boyut tek başına bir şey söylemiyor.
Bir modeli büyük ya da küçük olduğu için değil, kendi faturalarınızdaki sonucu için seçin.

[PARAGRAPH:bedeli]
Bu düzeni çalıştırmanın bedeli düşük.
Görsel okuma modeli ile bilgiyi çıkaran küçük model birlikte yaklaşık üç gigabayt tutuyor.
Sunucu ekran kartında belge başına yaklaşık iki virgül üç saniye sürdü.
Bu süre ofis bilgisayarında ölçülmedi.

[PARAGRAPH:sinirlar]
Bu sonuçlar kesin hüküm değil, ilk bulgu.
İki fatura kümesi de daha önce başka denemelerde açılmıştı.
Görsel okuma modeline yalnız "metni çıkar" dedik, kendi önerdiği komutları denemedik.
Gemma'nın hazır metinle başlangıcı da düşüktü, bu yüzden kazancın bir kısmı bu düşük başlangıçtan gelebilir.

[PARAGRAPH:kapanis]
Kendi faturalarınız için deneyeceğiniz sıra bu ölçüme göre şöyle.
Önce bir o si ar modeli koyun.
Görsel okuma modeli kullanacaksanız az sıkıştıran ayarla başlayın.
Gizli hata pahalıysa ikinci bir kontrol ekleyin ve insana giden işi hesaba katın.
Gemma'nın bu araçlarla en çok ne yapabildiğini özel testin ikinci bölümünde ölçtük.
Siz faturada gizli hatayı mı, insana giden işi mi daha pahalı sayarsınız?
