# Dil İstasyonu v107 — düzeltmeler

20 Ekim 2026.

## Görünüm ve kullanım

- v106'nın yeşil/krem teması ve genel renk geçersiz kılmaları kaldırıldı. v105'in mor/lacivert, açık ve OLED tema kuralları tekrar kullanılıyor.
- Site doğrudan mevcut çalışma ekranıyla açılır. Büyük sloganlı açılış kaldırıldı. Günlük çalışma alanına “Bugün” düğmesinden ulaşılır.
- Günlük alanın başlığı sadeleştirildi; dekoratif simgeler ve sloganlar kaldırıldı. Çalışma kategorileri, mod düğmeleri ve seviye kontrolleri daha az yer kaplar.
- v106'daki çevrimdışı çalışma, yerel ses kontrolleri ve oturumu kaydetme korunmuştur.

## İşlev düzeltmeleri

1. Yetersiz/boş kelime testi seçiminde eski soru ve cevap düğmeleri temizlenir.
2. Eş anlam testindeki hedef kelimeler yıldızlı seçimin dışından gelmez.
3. Yazım testi, seçili seviyede öğrenilmemiş kelime kalmadığında bütün seviyelere geçmez; aynı seviyedeki kelimelerle çalışır.
4. Bir seviyede az sayıda paragraf varsa diğer seviyeler bu listeye eklenmez.
5. Paragrafta yıldızlı kelime seçimi sessizce bütün paragraflara dönüşmez; kullanıcı başka bir seçim yapmaya yönlendirilir.
6. Boş paragraf listesi yeniden oluşturma döngüsüne girmez ve eski seçenekleri bırakmaz.
7. Boş paragrafta “Sonraki” düğmesi yanıltıcı tamamlandı mesajı üretmez.
8. Yazım ekranında seviye değişince aktif soru yenilenir.
9. Boş yıldızlı kart listesi “%100 öğrenildi” veya “Tebrikler” olarak gösterilmez.

Boş eş anlam ve yazım listeleri için de açık durum mesajları eklendi. Çevrimdışı sürümün okuma ekranında kalan eski “çevrimiçi ses denenir” açıklaması düzeltildi.

## Doğrulama ve sınırı

Dokuz hata, v106'dan alınan gerçek kaynak işlevleri kontrollü veri ve arayüz taklitleriyle çalıştırılarak yeniden üretildi; aynı kontroller v107 işlevleriyle geçti. JavaScript modülünün sözdizimi kontrolü de geçti. Yeşil tema bloğunun ve sloganın kaldırılması, doğrudan çalışma ekranıyla açılış ve ağ erişimi kısıtının korunması kaynak üzerinde kontrol edildi.

Bu kontroller tam uygulama veya görsel tarayıcı testi değildir. Açık yerel dosyanın tarayıcıyla incelenmesi bu oturumdaki güvenlik politikası tarafından engellendi. Bu sınır aşılmadı; v107 için canlı tarayıcı görüntüsü doğrulanmış olarak sunulmuyor. Testler kullanıcının tarayıcı kayıtlarına erişmedi.

Gerçek ses çıkışıyla ilgili v106 raporundaki sınır geçerlidir. Almanca dinleme için tarayıcının erişebildiği yerel Almanca ses paketi gerekir.

## Açma

`Dil_IstasyonuV107.html` dosyasını açın. Önceki sürümdeki ilerleme farklı yerel dosya adresinde görünmezse önceki dosyadan JSON yedeği alıp yeni sürümün **Ayarlar → Veriler** bölümüne yükleyin.

## Aynı dosyaya uygulanan slider ve arka plan düzeltmesi

Konuşma hızında kaydedilen değer, slider konumu, gösterilen sayı ve doluluk tek bir güncelleme işlevinde eşitlendi. 0,65–1,25 aralığındaki 13 adım, yuvarlama, sınırlar ve geçersiz değerler izole kaynak testleriyle doğrulandı. Sliderın üzerine gelince yüksekliğini veya tutamaç ölçeğini değiştiren kurallar kaldırıldı; doluluk yerel tarayıcı çizgisinde gösterilir. Ses seçimi yenilendiğinde odaktaki sliderın değeri ezilmez.

Arka plan `body` yerine belgenin kök zemininde çizilir. Gövdenin en az pencere yüksekliğini kaplaması, dinamik pencere yüksekliği, tam ekran ve ızgara katmanlarının tekrar kuralları düzenlendi. Böylece içerik kısa olduğunda veya pencere büyütüldüğünde gövde boyuna bağlı bir arka plan kesilmesinin kaynağı kaldırıldı. Bu bölümün CSS kuralları kaynak üzerinde kontrol edildi; canlı tam ekran görüntüsü doğrulanamadı.

Yeni HTML sekmesi açmak gerekmez; aynı v107 sekmesini **Ctrl+R** ile yenileyin.

27 Ekim — Tema renklerinin tutarlılığı

- Gece İstasyonu, Kâğıt & Mürekkep ve OLED için metin, yüzey, vurgu ve vurgu üzerindeki yazı renkleri eşlendi.
- Eski sabit renklerin normal/seçili düğmelere, seviye iç etiketlerine, form alanlarına, cevap seçeneklerine ve doğru/yanlış bildirimlerine sızması için ortak öncelikli tema kuralları eklendi.
- Yazım ekranının anlam ve harf ipucu renkleri temaya bağlandı. Açık temada mono yazı tipi seçimi yeniden uygulanır.
- Kaynak renklerinden hesaplanan 27 metin/zemin kontrast çifti 4,5:1 eşiğini geçti. Bu ölçüm tarayıcıda hesaplanan stilleri veya cam yüzeylerin görsel sonucunu doğrulamaz.
- JavaScript sözdizimi, 9 mevcut işlev regresyonu ve slider testleri geçti. Canlı tarayıcı kontrolü yapılamadı.

27 Ekim — Ayrı sayfalar ve gezinme

- Ana sayfa, Kelime çalış, Okuma, Sınavlar, Kütüphanem ve Ayarlar ekranları eklendi. Her çalışma ekranı yalnızca ilgili alt menüyü gösterir.
- Adresin #/ bölümündeki sayfa yolları, geri/ileri gezinme ve son sayfanın hatırlanması eklendi. HTML tek dosya olarak çevrimdışı çalışır.
- Ayar kontrolleri kopyalanmadan ayrı sayfaya taşındı. Eski dinleyiciler ve kayıtlar korunur.
- Yıldızlılar ekranından çıkışta önceki seviye geri yüklenir; sayfa yenileme sonrasında da geçici STAR filtresi diğer çalışmalara sızmaz.
- Günlük oturumdan başka sayfaya geçiş taslağı kaydeder. Oturum sonu özetinden ana sayfaya dönüş ve yanlış dilde artikel bağlantısı için korumalar eklendi.
- Eski kategori çubuğu gizlendi; eski klavye kısayolları yeni sayfalara yönlendirilir. Ayarlar sayfasında gizli çalışma ekranlarının kısayolları engellenir.
- Yeni sayfaları aşağı kaçıran eski otomatik kaydırma devre dışı bırakıldı; odak modu kendi kaydırmasını kullanır.
- 11 ayrı gezinme senaryosu yalıtılmış JavaScript ortamında geçti. JavaScript sözdizimi, önceki 9 hata senaryosu, slider kontrolleri ve 27 tema kontrast çifti geçti. Canlı tarayıcı görünümü ve gerçek tarayıcı geçmişi bu oturumda doğrulanamadı.

Ortak ekran ölçüleri ve sakinleştirme

- Tüm sayfalar 1120 px ortak azami dış genişliğe bağlandı; küçük pencerelerde mevcut alanı doldurur. Ayarların 56/60 rem ayrı genişlik sınırları kaldırıldı.
- Sayfa başlıkları, ayar çerçevesi ve ana çalışma kartlarının dış kenarları eşlendi. Ayar yazıları biraz büyütüldü; iç boşluklar ortak ölçüye bağlandı.
- Cam bulanıklığı ve gölgeler hafifletildi, düğmelerde hover parlaması kaldırıldı. Kayan menü ve basılma geri bildirimi korunarak geçişler kısaltıldı; açılış simgesi 1 saniyeye indirildi.
- Sözdizimi, slider/ayar kontrolleri, 27 tema kontrast çifti ve ortak genişlik kaynak kontrolleri geçti. Canlı tarayıcı görünümü doğrulanamadı.

İstatistik ekranı hizaları ve kullanıcı metinleri

- Yanlış/yıldızlı kelime satırları, esnek metin sütunu ve sabit 2,65 rem işlem düğmesiyle hizalandı. Liste içindeki sabit yükseklik ve yarım satır görüntüsü kaldırıldı.
- Küçük işlem düğmelerini gereksiz büyüten genel flex:1 kuralı kaldırıldı; seçim gruplarının esnek düğme düzeni korundu.
- Görünür istatistik başlıkları, doğruluk etiketi, boş durum metni, geçmiş açıklaması ve belge başlığındaki sürüm etiketleri temizlendi. Kayıt anahtarları, kimlikler ve hesaplamalar korunur.
- Satır üretimi, boş liste, HTML kaçışı, görünür sürüm etiketi taraması, sayfa gezinmesi, sözdizimi ve tema kontrast kontrolleri geçti. Canlı görsel doğrulama yapılamadı.

Daha büyük ve sade varsayılan görünüm

- Masaüstünde temel yazı ölçüsü 16'dan 17 px'e, ortak azami genişlik 1120'den 1200 px'e çıkarıldı. Telefonlarda mevcut temel ölçü korundu.
- Kelime ekranında üç ana çalışma türü öne alındı. Diğer türler açılabilir listede erişilebilir; seçili ileri çalışma türü ana satırda görünür kalır.
- Seviye seçimi varsayılan olarak kapalı bir bölüm oldu; güncel seviye başlıkta görünür ve seçimden sonra bölüm kapanır.
- Tekrarlanan üst çalışma çubukları, Ayarlar kısayolu, dil alt yazısı ve ana sayfadaki yinelenen sayfa kısayolları kaldırıldı. Gezinme ve dil değiştirme korunur.
- Ana sayfa ilerleme özeti, ayrıntılı günlük hedefler/kelime listeleri ve klavye yardımı açılabilir bölümlere taşındı. Mevcut öğeler kopyalanmadan taşındığı için kimlikleri ve olay dinleyicileri korunur.
- Özet başlıklarında Enter/Boşluk tuşlarının gizli çalışma kısayollarına taşması engellendi.
- 13 gezinme senaryosu, kayan kapsül, sliderlar, ayarlar ve istatistik satırı kaynak testleri geçti. Canlı görsel doğrulama yapılamadı.

Mini senaryolar ve karıştırma alıştırmaları

- İngilizce ve Almanca için üçer görev eklendi: kafede sipariş, istasyona yol tarifi, kısa iş görüşmesi. Toplam 6 görev / 18 diyalog adımı içerir. Her seçim için açıklama, isteğe bağlı Türkçe çeviri ve mevcut yerel ses motoruyla dinleme bulunur.
- Ana sayfaya tek bir Bugünkü görev kartı eklendi. Tüm görevler Okuma → Mini senaryolar altında açılır. Seçilen görevdeki adım, cevaplar, en iyi sonuç ve tamamlanma sayısı dil başına kaydedilir.
- Kelime testinde yanlış seçilen kelime, sorunun doğru kelimesiyle eşleştirilerek dil başına en fazla 40 çift saklanır. Çift tıklamalar, doğru cevaplar, geçersiz seçenekler ve aynı anlama sahip eşler yeni karışıklık üretmez.
- Kelime çalış → Diğer çalışmalar → Karıştırdıkların ekranında kişisel çiftler ile hazır çiftler ayrı etiketlenir. Hazır çiftler: EN borrow/lend, say/tell, bring/take; DE kennen/wissen, bekommen/werden, als/wenn. Her çiftte kısa açıklama ve iki soru vardır.
- Karıştırma listeleri sayfalanır; tüm saklanan çiftlere erişilebilir. Tam doğru tur serileri saklanır. Yeni alıştırmaların sonuçları ayrı tutulur; kelime tekrar takvimine sahte kelime kayıtları eklenmez.
- Yeni özellikler cihazda çalışır, yeni ağ veya paket bağımlılığı yoktur. Yerel ses bulunmadığında okuma ve cevaplama kullanılabilir.
- Sayfa ve geçici yıldızlı seviye tercihlerinin yeni kayıtları yedek biçimiyle uyumlu JSON metinleri olarak saklanır; eski ham metin tercihleri okunmaya devam eder.
- Altı görev, 18 diyalog adımı ve altı hazır çift için veri/puanlama testleri; taslak geri açma, çift cevap/bitirme koruması, aynı sayfada yeniden başlama, yanlış seçim yakalama, dil ayrımı ve JSON kayıt testleri geçti. Önceki gezinme, slider, istatistik, tema kontrastı ve boş seçim regresyonları da geçti.
- Testler kaynak ve yalıtılmış DOM örnekleriyle yapıldı. Gerçek tarayıcı görünümü ve ses çıktısı bu oturumda doğrulanamadı.

Öğrenme odaklı ortak arayüz düzeni

- Üst yapı tek çubukta toplandı: küçük logo, Bugün / Çalış / Kütüphanem / Ayarlar ve öğrenme dili seçimi. Eski ayrı marka ve araç paneli gizlendi.
- Çalış bölümünde Kelime, Dinleme, Diyalog, Okuma ve Sınav grupları oluşturuldu. Alt menüler yalnız ilgili gruptaki çalışmaları gösterir; son çalışma bağlantısı hatırlanır.
- Seviye seçimi ve odak kontrolü sayfa başlığının sağına taşındı. Seviye menüsü seçim, dışarı tıklama ve Escape ile kapanır. Günlük oturum şeridi, üst çubuğun ölçülen yüksekliğinin altında kalır.
- Ana sayfada tek bir günlük çalışma düğmesi, küçük hedef göstergesi ve görev kartı öne alındı. Oturum planı, seviye ve taslak seçenekleri açılabilir bölüme taşındı.
- Kelime kartında iki ana cevap düğmesi ve küçük geri alma kontrolü kullanıldı.
- Ayarlar masaüstünde sol kategori listesi / sağ içerik düzenine geçti. Genel, Ses, Görünüm, Kelime listesi ve Yedekler kategorileri vardır. Ses kontrolleri ve günlük hedef alanları kopyalanmadan ilgili bölümlere taşındı. Mobilde kategoriler üstte gösterilir.
- Karıştırdıkların Kütüphanem'e taşındı. Eski kelime sayfası bağlantısı yeni konuma yönlenir.
- Yıldızlılar arama, 20 satırlık sayfalama, yıldız kaldırma ve çalışma başlatma içeren liste oldu. Görünmeyen kartın klavye kısayollarıyla cevaplanması engellendi.
- Özgün dosya çalışma klasöründeki v107-before-workspace.html kopyasında korunur. Çevrimdışı tek dosya teslimi ve öğrenme kayıt anahtarları korunmuştur.
- Yeni yerleşim testleri: dört ana bölüm, beş çalışma grubu, eski bağlantılar, son çalışma, ses paneli/ana sayfa alanlarının mevcut öğeleri taşıması, taslak devamı, liste arama/sayfalama/yıldız kaldırma ve klavye koruması geçti.
- Önceki 13 gezinme senaryosu, senaryo/karıştırma işlevleri, kayan kapsül, sliderlar, ayarlar, istatistikler, 9 boş seçim regresyonu ve 27 renk kontrast çifti geçti. Testler kaynak ve yalıtılmış DOM ortamındadır; canlı tarayıcı görünümü/ses çıktısı doğrulanamadı.

Çevrimdışı ses ve kompakt çalışma kontrolleri

- Çalışma başlığının sağında yalnız kısa seviye düğmesi ve ⋯ seçenek menüsü bırakıldı. Odak, ek çalışma türleri ve Ses ayarları aynı menüye taşındı.
- Eski ses kuyruğu tek bir güncel kuyrukla değiştirildi. Yalnız localService=true olarak bildirilen, hedef dille eşleşen sesler kabul edilir; çevrimiçi seslere veya yanlış dilde sese geçiş yapılmaz.
- Yerel ses zaten hazırsa ilk speak çağrısı gecikmeli zamanlayıcıya taşınmadan düğmenin etkinleştirme görevinde başlar. Geç gelen ses listeleri üç saniyeye kadar beklenir; iptal edilmiş isteklerin bekleyicileri temizlenir.
- Gerçek onstart gelmeden çalıyor durumu gösterilmez. Başarısız yerel ses için başka bir yerel ses varsa sınırlı geçiş yapılır. İzin, sessiz ses düzeyi, motor, donanım ve bulunamayan ses durumları ayrılır.
- Hata oynatıcıda ve dilin ses ayarında görünür kalır. Sesleri yenileme, kurulum yardımı, dil başına deneme ve oynatıcıdan Ses ayarlarına geçiş eklendi. Aynı ses listesi için seçim alanları tekrar oluşturulmaz.
- Windows SAPI/OneCore ses kayıtlarında Microsoft Zira Desktop (İngilizce) ve Microsoft Tolga (Türkçe) bulundu; Almanca ses görünmedi. Bu envanter tarayıcının aynı sesleri gerçekten oynatabildiğini doğrulamaz.
- Yalıtılmış ses motoru testleri: yalnız yerel sesler, aynı görevde başlatma, doğru yaşam döngüsü durumları, yerel alternatif, gecikmiş/iptal edilmiş ses listesi, sessiz ses düzeyi, izin hatası, ses düzeyi değiştirme, duraklat/devam, sıra araları, seçicilerin korunması ve kalıcı hata bilgisi geçti.
- Önceki arayüz/gezinme, senaryo entegrasyonu, slider, istatistik, dokuz boş seçim regresyonu ve 27 renk kontrast çifti de geçti. Canlı tarayıcı görünümü ve duyulabilir ses çıktısı doğrulanamadı.

2026-10-28 — Kayıtlı çevrimdışı İngilizce ses paketi

- Tarayıcının yerel konuşma motoruna bağımlılığı azaltmak için Windows Microsoft Zira ile 5.169 İngilizce WAV kaydı üretildi. Tüm kayıtlar PCM 16 bit mono 22.050 Hz; toplam 376.979.474 bayt ve yaklaşık 142,4 dakika. Dosya yapıları ve sessiz olmamaları denetlendi, bozuk/sessiz kayıt bulunmadı.
- Kayıtlar İngilizce kelimeleri, örnek cümleleri ve derlenen diyalog/okuma içeriklerini kapsar. İki deneme sesi HTML içine gömülüdür; 5.167 dizin girdisi yan klasördeki WAV dosyalarını kullanır. HTML ve Dil_Istasyonu_Ses klasörü birlikte taşınmalıdır; önceki tek dosya tesliminden farklıdır.
- Tam metin kaydı önceliklidir. Metnin tüm sözcükleri kayıtlıysa kelime kelime dinleme yapılır ve bu durum gösterilir. Bilinmeyen metinde yerel konuşma motoru denenir. Her yeni kullanıcı metninin kaydı bulunduğu iddia edilmez.
- Ayarlar → Ses bölümüne Kayıtlı sesler / Cihazın ses motoru seçimi eklendi. Varsayılan kayıtlı seslerdir. Yerel konuşma API'si bulunmasa da kayıtlı İngilizce deneme düğmesi kullanılabilir.
- HTMLAudio oynatıcısı gerçek playing olayında durum bildirir; durdurma eski geri çağrıları geçersiz kılar. Duraklat/devam, tekrar, yavaş dinleme, perdeyi koruyan hız ayarı ve canlı ses düzeyi desteklenir. Eksik klasör ve oynatma izni hataları kalıcı açıklama gösterir.
- Almanca için bu bilgisayarda yerel ses bulunmadı; Almanca kayıt üretilmedi. Almanca İngilizce sesle okunmaz; ayarlarda yerel Almanca ses kurulum gereksinimi açıklanır.
- CSP'de yalnız medya için file: kaynağı eklendi; connect-src 'none' korunur. Kayıt oynatmak için ağ gerekmez.
- İki ses test paketi geçti: yerel motor seçim/başlatma/iptal testleri ve kayıtlı oynatıcı yaşam döngüsü, dil ayrımı, kaynak seçimi, izin/dosya hataları, ses düzeyi, hız, tekrar, sıra araları, duraklat/devam testleri. Dizin içindeki her ses yolu ve gömülü WAV başlıkları doğrulandı. Modül sözdizimi kontrolü geçti.
- Önceki gezinme, ortak yerleşim, kayan sekme, senaryo verisi/entegrasyonu, dokuz boş seçim regresyonu, slider, ayar, istatistik ve 27 tema kontrast kontrolü de geçti.
- Bu kontroller kaynak, gerçek WAV verileri ve yalıtılmış DOM/HTMLAudio örnekleri üzerindedir. Canlı tarayıcı görünümü ve duyulabilir uygulama sesi bu oturumda doğrulanamadı.
- Taşınabilir teslim: Dil_Istasyonu_Cevrimdisi_Sesli.zip; kurulum açıklaması SES_PAKETI_OKU.txt.


2026-10-28 — Üç dilde gömülü motor ve arayüz dil düzeltmeleri

- Önceki İngilizce WAV klasörü çözümünün üç dili ve taşınabilir tek HTML kullanımını karşılamadığı giderildi. eSpeak NG 1.49.1 tarayıcı motoru ve dil verileri HTML'e gömüldü. Varsayılan Gömülü motor seçimiyle İngilizce, Almanca ve Türkçe, Windows konuşma paketi veya ses klasörü olmadan üretilir. Motor sentetik/mekanik tınılıdır; doğal sinir ağı sesi olduğu iddia edilmez.
- Geliştirme sırasında ağ izni alınarak upstream'in yönlendirdiği ReadBeyond demosundan motor ve veri dosyaları alındı. Kurulum programı çalıştırılmadı. Kaynak adresleri, SHA-256 özetleri, GPL v3+ metni, orijinal dosyalar ve 1.49.1 kaynak arşivi kaynaklar/ içinde korunur. Bu bir bağımsız güvenlik sertifikasyonu değildir.
- Motor worker'ında fetch/XMLHttpRequest/WebSocket devre dışıdır; dil verisi ağdan alınmaz. Başlangıç eval çağrısı kaldırıldı. Gerçek motor, dinamik kod üretimi kapalı Node VM ortamında üç dilde sessiz olmayan PCM WAV üretti; 90 ilave okuma tamamlandı.
- Üretilen sesler sınırlı bellekte tutulur; tekrar aynı kaydı hızlı başlatır. Duraklat/devam, canlı ses düzeyi, ses hızı, iptal, eski yanıtların reddi ve blob adreslerinin temizlenmesi test edildi. Öğrenme dili değişiminde önceki ses durur.
- 393 ek arayüz çevirisi eklendi. Gönderilen ekranlardaki üst menü, ayar kategorileri, günlük hedef başlıkları, giriş etiketleri ve kaydet düğmesi EN/DE çevrilir. Görünüm, atölye, sınav, istatistik ve senaryo açıklamalarındaki eksikler de tamamlandı.
- Çeviri katmanı ilk metni sonsuza kadar saklamak yerine son uygulama değerini izler; değişen sayaçlar ve aria-label değerleri eski durumuna dönmez. TR/EN/DE gidiş dönüşleri, karakter değişikliği, boşluklar ve gözlemci kararlılığı test edildi. Ders kelimeleri ve özellikle Türkçe karşılıklar arayüz olarak çevrilmez.
- Üst dil menüsünde Öğrenme dili ve Arayüz dili açıkça ayrıldı. Arayüz dili değiştirmek öğrenme dilini değiştirmez. Uzun etiketler satıra geçebilir; 1100 piksel altında üst gezinme ayrı satıra yerleşir.
- index.html, göreli manifest ve service worker eklendi. HTTPS yayınında ilk ziyaret sonrası uygulama ve içindeki motor önbelleğe alınır. Ayrı 360 MB kayıt indirmesi varsayılan kullanımda gerekli değildir. Yerel HTML doğrudan çevrimdışıdır; web adresinin ilk açılışı internet ister. GitHub'a yayın yapılmadı.
- Service worker testleri: depo alt yolu, küçük kabuk kaydı, çevrimdışı sayfa dönüşü, yalnız bu uygulamanın eski önbelleğini temizleme ve isteğe bağlı kayıtlar için Range/206/416 yanıtları geçti. 17 test dosyası tamamlandı; önceki gezinme, öğrenme, slider, ayar, istatistik ve 27 renk kontrast kontrolü de geçti.
- Kontroller kaynak, DOM/HTMLAudio örnekleri, önbellek benzetimi ve gerçek konuşma çekirdeği üzerindedir. Canlı tarayıcı görünümü ve hoparlörden duyulan ses doğrulanamadı; tüm hataların giderildiği iddia edilmez.

2026-10-28 — Kullanıcı isteğiyle robotik ses motorunun kaldırılması

- Gömülü konuşma motoru, dil verileri, worker, üretilen örnekler ve indirilen motor kaynakları kaldırıldı.
- Uygulamada yalnız cihazın yerel olarak bildirdiği, hedef dille eşleşen sesler kullanılır. Eski motor/kayıt kaynağı tercihi yerel sese geçirildi.
- Kullanılamayan diller ayarlarda açıkça gösterilir. Üç dilde her cihazda sesli çalışma iddiası kaldırıldı.
- Çevrimdışı ders içeriği ve web önbelleği korunur. Ses motoru/ek kayıt paketi olmadan yayın paketi yenilendi.
- Sözdizimi, yerel ses kuyruğu, dil çevirisi ve çevrimdışı sayfa önbelleği testleri geçti. Canlı tarayıcı sesi doğrulanmadı.


2026-10-28 — Doğal çevrimdışı sinir ağı sesi

- Supertonic 3 FP32 modeli ve Microsoft ONNX Runtime Web 1.31.1 ile İngilizce, Almanca ve Türkçe eklendi. Piper/eSpeak ses motoru kullanılmaz. Model WebAssembly worker'ında cihazda çalışır, metin sunucuya gönderilmez.
- 12 kalite adımı, dört üretici ses profili, 44.100 Hz mono PCM WAV kullanılır. Metin önce hazırlanır ve tek medya olarak oynatılır; sentez hızının ses hızından yavaş olduğu cihazlarda parça aralarındaki bekleme konuşmanın ortasına taşınmaz. İlk hazırlık ve uzun metinler daha fazla zaman gerektirir; örnek CPU testinde yaklaşık 3 saniyelik konuşma 5–6 saniyede üretildi.
- Hazır sesler en fazla 20 metin/24 MiB bellekte saklanır. Tekrar dinleme tıklama görevinde başlayabilir. Duraklat/devam, canlı ses düzeyi, perdeyi koruyan hız, tekrar ve dil değişiminde durdurma kontrol edildi.
- Gerçek testte iptal mesajının sentez tamamlanana kadar gecikebildiği bulundu. Denoise adımları arasında event loop'a dönüş eklendi; gerçek modelle hazırlık ortasında iptal testi geçti. Eski yanıtlar yeni okumayı başlatamaz. Başarısız doğal seste düşük kaliteli motora otomatik geçiş yapılmaz.
- Model ve WASM verileri toplam 412.924.125 bayt. Yerel dosya kullanımına uygun 36 parça üretildi; en büyük parça 16.777.288 bayt. HTML ve neural/ klasörü birlikte tutulur. Webde ziyaretçi ZIP veya program kurmaz; ilk kullanımda dosyalar siteden yüklenir ve service worker önbelleğine alınır. Tüm parçalar kaydedilmeden ses için çevrimdışı hazır durumu gösterilmez.
- Runtime arşivi npm SHA-512 değeriyle, büyük modeller sabit üretici revizyonunun LFS SHA-256 değerleriyle eşleşti. Üretilen her parça ve birleştirilen model özeti denetlendi. OSV'de runtime 1.31.1 sorgusu kayıt döndürmedi; bilinmeyen açıklar veya tüm bağımlılıklar için garanti sayılmaz. Kaynak deposunun arşivli olduğu raporda belirtildi. Lisanslar ve kaynak özetleri pakettedir.
- 15 yalıtılmış UI/oynatıcı/gerileme testi; gerçek model worker testi ve tam parça bütünlük kontrolü geçti. Model çekirdeği aynı WebAssembly sürümüyle EN/DE/TR WAV üretti ve iptal/yanlış dil denemelerini geçti. Canlı tarayıcı görünümü ve ses donanımı doğrulanamadı; en doğal ses olduğu yönünde mutlak karşılaştırma iddiası yoktur.


2026-10-28 — İlk bağlantıda otomatik çevrimdışı hazırlık

- İlk web ziyaretinde bütün ses parçaları otomatik kaydedilir. Kullanıcıya ZIP/program kurulum adımı sunulmaz. İlerleme göstergesi eklendi. Eksik kayıtlar bağlantı döndüğünde sürdürülür; tamamlanan dosyalar tekrar indirilmez.
- Çevrimdışı yeniden açılış kurulu service worker ile devam eder; kayıt yenilemesi için zorunlu ağ isteği yapılmaz. Güncelleme isteği başarısız olsa da mevcut kayıt kullanılabilir.
- Hazır durumu yalnız tüm parçalar önbellekte doğrulanınca gösterilir. Alan, HTTP ve bağlantı hataları ayrı ele alınır. Tarayıcı verileri silinirse yeniden bağlantı gerekir.
- Kullanıcı model dosyaları %100 okunduktan sonra başlatma hatası bildirdi. İç içe modül/blob başlatması tek klasik worker'a dönüştürüldü; aynı model ve ses profilleri korunur. Webde aynı kaynaktan statik worker kullanılır. Gerçek hata kodu/mesajı ve yükleme aşaması açılan Hata ayrıntısı bölümünde korunur.
- Yeni worker gerçek modellerle, Node API'leri ve SharedArrayBuffer kurucusu olmayan, dinamik JavaScript üretimi kapalı hesaplama ortamında ses üretti. Bu canlı tarayıcı doğrulaması değildir. Kullanıcının güncel sayfada sonucu yeniden doğrulaması beklenir.
- Otomatik kayıt, kesilme/devam, tekrar indirmeme, kota/404 ve çevrimdışı başlangıç testleri geçti.


2026-10-28 — Açılışta arka plan ses hazırlığı

- Kullanıcı tam uygulamadaki sesin çalıştığını doğruladı. Aynı model ve kalite ayarları korundu.
- Sayfanın ilk çiziminden sonra uygun boş zamanda doğal ses motoru hazırlanır. Yerel dosyada doğrudan; webde ilk ziyaret önbellek kaydından sonra başlar. Dinle isteği aynı başlangıç sözünü paylaşır; ikinci worker veya ikinci model yüklemesi yapılmaz.
- Otomatik ses çalınmaz. Görünmeyen sekmeler otomatik model başlatmaz; cihaz sesi seçiliyken doğal motorun açılışı atlanır. İlerleme ve hazır durumu gösterilir. Arka plan hataları okumayı engelleyen pencere açmaz; elle yeniden deneme mümkündür.
- Yeni metin üretme süresi devam eder; ön hazırlık tüm konuşmaları anında üretme iddiası taşımaz.
- Boş zamanda başlatma, tek worker, otomatik çalmama, web önbelleği sıralaması, bağlantı sonrası devam, görünmeyen sekme ve kaynak seçimi, sessiz hata ve hazırlık sırasında Dinle testleri geçti. Önceki ses, çevrimdışı başlangıç/kayıt ve arayüz dil kontrolleri de geçti.

2026-10-28 — Performans düzenlemesi

- Model parçalarında Uint8Array.from + karakter başına callback yerine önceden ayrılmış tampon ve düz döngü kullanıldı. 12 MiB karşılaştırmasında aynı bayt çıktısı doğrulandı: Node yerel ölçümünde 902 ms → 22 ms. Bu uçtan uca tarayıcı hızlanma ölçümü değildir.
- Tekrarlanan arayüz çevirileri 1500 girdilik sınırlı önbelleğe alındı; dil ve ham metin anahtara dahildir. Değişen sayaçlar ve dil dönüşleri korunur.
- Değişmeyen ses durum yazıları tekrar DOM'a yazılmaz. Hazır ses önbelleği kullanılan kaydı öne alır; sık dinlenen kayıtlar daha uzun tutulur.
- Kullanılmayan ikinci runtime metni HTML'den kaldırıldı. Ses modeli ve 12 kalite adımı değiştirilmedi.
- Ses, arka plan hazırlığı, çeviri, çevrimdışı başlangıç, önbellek, ortak yerleşim ve 13 gezinme senaryosu testleri geçti. Canlı tarayıcıdaki toplam açılış ve kare hızı ölçülmedi.

## 2026-10-28 — Kart sesini tıklamadan önce hazırlama
- Görünen kartın kelimesi ve örnek cümlesi, çizimden sonra arka planda hazırlanır; otomatik çalmaz.
- Aynı ses için tıklama ile arka plan hazırlığı aynı işi paylaşır; mükerrer sentez yoktur.
- Farklı bir dinleme isteği, arka plan sentezini iptal ederek öncelik alır.
- Gizli sekmede/ayarlar ekranında kart sentezi yapılmaz; bütün sözlük topluca hazırlanmaz.
- Mevcut ses modeli ve 12 kalite adımı korunmuştur. İlk yükleme ve yeni uzun metinlerin üretim süresi ortadan kalkmış değildir.
- İstemci yarış/iptal/önbellek, kart hazırlama, başlangıç, çeviri, sayfa gezinme ve çevrimdışı açılış testleri geçti. Canlı tarayıcıda uçtan uca gecikme ölçülmedi.

## 2026-10-29 — Sakin ve tutarlı temalar
- Kâğıt & Mürekkep: kırık beyaz yüzeyler, koyu yeşil mürekkep, petrol yeşili vurgu.
- Gece Mavisi: lacivert yüzeyler, açık gri yazılar, yumuşak mavi vurgu. OLED tercihi korunur.
- Yeni kullanıcılar açık ve düz tema ile başlar; kayıtlı tema tercihleri korunur.
- Ana yüzeylerde cam bulanıklığı, parlama ve gölgeler kaldırıldı. Sekme hareketleri ve basma geri bildirimi korunur.
- Ana metin, yardımcı metin, vurgu üzerindeki metin ve seçili metin renk çiftleri üç temada en az 4,5:1 kontrast kontrolünden geçti.
- Gezinme, dil değiştirme ve çevrimdışı yapı testleri geçti. Canlı tarayıcıda görsel doğrulama yapılmadı.

## 2026-10-29 — Keten zemin ve font seçimi
- Açık temanın beyaza yakın yüzeyleri sıcak taş/keten tonlarına çekildi; yardımcı yazılar koyulaştırıldı. Ana kontrast çiftleri yeniden doğrulandı.
- Görünüm ayarlarına örnek satırlı font seçimi eklendi: Segoe UI, Trebuchet MS, Verdana, Tahoma, Georgia, Consolas.
- Yeni seçenekler kaydetme, geri yükleme ve doğrulama listelerine dahil edildi. Cihazdaki fontlar kullanılır, eksik fontta yerel alternatif devreye girer; ağdan font indirilmez.
- Font seçimi, çeviri, arayüz yapısı ve kontrast kontrolleri geçti. Canlı görsel kontrol yapılmadı.

## 2026-10-29 — Ses hazırlığını açılışta erkene alma
- Web ses dosyaları Service Worker kurulumunu beklemeden onunla paralel kaydedilmeye başlar.
- Modeli bellekte açma için boşta bekleme sınırı 1500 ms yerine 100 ms; boşta çalışma API'si yoksa başlangıç gecikmesi kaldırıldı.
- Yerel dosyada ağdan indirme yapılmaz; aynı klasördeki model kullanılır.
- İlk kurulum, bağlantısız tekrar açılış, başarısız worker kaydı, ses istemcisi ve font seçim testleri geçti.

## 2026-10-29 — Kullanıcının sıcak renk paleti ve belirgin tipografi
- Açık temada #321e09, #a05f1d, #fb9d3e, #fdcb99, #fffaf5 paleti uygulandı. Yardımcı renkler kontrast için türetildi.
- Varsayılan school font tercihi Trebuchet + Georgia olarak düzenlendi: arayüz Trebuchet MS, ana kelimeler Georgia. Segoe UI ayrı seçenek olarak korunur.
- Ana kontrast çiftleri ve altı font seçeneğinin kaydetme/değiştirme kontrolleri geçti. Canlı tarayıcı görsel kontrolü yapılmadı.

## 2026-10-29 — Hazır kayıtları koruma ve sonraki kartları önden hazırlama
- Görünen kelimeden sonra sıradaki üç kelime, ardından mevcut örnek cümle arka planda sentezlenir.
- IndexedDB destekleniyorsa hazırlanmış kayıtlar yenilemeler arasında saklanır. Dil, ses profili, metin ve model/kalite sürümü anahtara dahildir.
- En fazla 40 kayıt; 2 MB üzerindeki kayıtlar diske yazılmaz. Depolama kullanılamıyorsa bellek önbelleği ve mevcut motor çalışmaya devam eder.
- Kayıtlı ses dinleme isteği, motorun başlatılmasını ve yeniden sentezi atlar. Yeni metinlerin ilk üretim maliyeti devam eder.
- Kalıcı kayıt, depolama sınırı/alternatif yol, motoru atlayan oynatma, üç kart önden hazırlama ve çevrimdışı başlangıç testleri geçti. Canlı tarayıcıdaki süre ölçülmedi.

## 2026-10-29 — Zeytin paleti, gömülü Source fontları ve ses başlangıcı
- Kullanıcının dördüncü paletinden zeytin/adaçayı açık tema oluşturuldu; ana kontrast çiftleri en az 4,5:1.
- Kullanıcının yeniden izin isteme talebi üzerine ağ izni alındı. Adobe'nin resmî depolarından Source Sans 3 / Source Serif 4 orijinal WOFF2 dosyaları alındı, lisansları ve SHA-256 köken kaydı eklendi. Fontlar HTML'e gömülü: çevrimdışı çalışır, CDN yoktur.
- Ana yazı Source Sans 3; büyük kelimeler Source Serif 4. Akademik seçim Source Serif 4 kullanır; sistem fontları ayrı tercihler olarak korunur.
- Mevcut kartın örnek cümlesi, sonraki kartların seslerinden önce hazırlanır. 300 karakteri aşan okumalar 230 karakter hedefli bölümlere ayrılır; ilk bölüm hazır olunca çalar, sonraki bölüm oynatma sırasında hazırlanır.
- Denoising döngüsündeki tekrar eden iç içe dizi dönüştürmeleri kaldırıldı; ara ONNX tensörleri başarı/iptal durumlarında serbest bırakılır. 12 kalite adımı ve FP32 model korunur.
- Node hesaplama ortamında kısa cümle: önce 3327 ms, sonra 3284 ms; bu fark belirgin hızlanma kanıtı değildir. İlk ses üretim maliyeti devam eder. Canlı tarayıcı gecikmesi ölçülmedi.
- Gerçek modelle EN/DE/TR ses, iptal, kaynak temizliği, eşdeğer deterministik çıktı, bölüm bölüm başlangıç, önbellek, font dosyası/boyut/hash/lisans, gezinme, çeviri ve kontrast testleri geçti.


## Hazır doğal kayıtlar ve sakin arayüz — 30 Ekim 2026

4.736 MP3 kayıt tamamlandı (yaklaşık 293 dakika, 283 MB). Hazır kayıtlar model başlatmadan doğrudan oynatılır; görünen kart ve yakınındaki sesler önceden yüklenir. İlk HTTPS ziyaretinde kayıtlar ve özel metin modeli otomatik saklanır. Ağ/disk kotası ilk kurulumu etkiler; özel metin sentezi anlık değildir.

Adaçayı teması, gömülü Source Sans/Serif ve Atkinson, altı font seçimi ve daha sakin yüzeyler eklendi. Tercihler ve öğrenme verileri korunur. Üretim araçları varsayılan iki işçi ve düşük öncelikle sınırlandı; ziyaretçilere dağıtılmaz.

Doğrulama: 4.736 dosyada tüm MPEG çerçeveleri, manifest SHA-384 bilgileri ve 4.346 kelime/örnek eşleşmesi geçti. Üç dilde gerçek Windows MP3 çözümleme örnekleri, 438 yerelleştirme girdisi, doğrudan oynatma/iptal/önbellek, ilk ziyaret kaydı, service worker, çevrimdışı açılış, tema kontrastı, font dosyaları ve sayfa yönlendirme testleri geçti. Canlı tarayıcı görünümü, gerçek HTTPS yayını ve hoparlörden dinleme bu oturumda doğrulanmadı.


### Kelime takibi ve arka plan düzeltmesi
Hazır MP3 ve üretilen sesler artık cümledeki kelime işaretlerini başlatır. Takip gerçek media.currentTime/duration üzerinden yaklaşık hesaplanır; MP3 içinde gerçek kelime zaman damgası yoktur. Duraklatma, geri sarma/tekrar ve durdurmada timer temizliği test edildi. Uzun parçalarda metin ofseti korunur. Ambient ve Soft Gradient renkleri önceki sadeleştirmede şeffaf kaldığından görünmüyordu; üç temada görünür renkler geri eklendi. Kaynak ve oynatıcı benzetim testleri geçti; canlı görsel/işitsel doğrulama yapılmadı.


### Ses üzerinden kelime hizalaması
Önceki süreye dayalı tahmin kaldırıldı. 3002 İngilizce/Almanca çok kelimeli kayıtta 29112 kelime konumu CTC forced alignment ile orijinal PCM sesinden çıkarıldı. MP3 kodlama gecikmesi üç gerçek çözümleme örneğinde 673 örnek (15,26 ms) ölçüldü; zamanlara 15 ms eklendi. Başlangıç/bitiş zamanları HTML manifestine gömülüdür; ilave model veya ses indirme gerektirmez. Vurgu media.currentTime üzerinden ilerler, sessizlikte söner; hız/duraklatma/tekrar ve geri sarma test edildi. Özel metinlerde zaman verisi yoksa tahmini kelime vurgusu gösterilmez. Otomatik hizalama insan tarafından her kelimede dinlenerek doğrulanmadı; küçük sınır sapmaları olabilir.


### Hazır cümleyi tekrar dinleme
Hazır MP3 oynatıcıları dinleme sonunda kaynakları temizlenmeden başa sarılıp en fazla sekiz öğelik bellek havuzuna döner. Aynı cümleyi yeniden dinlemek yeni Audio veya yeniden load çağrısı gerektirmez. Hatalı medya havuza alınmaz; eski öğeler sınır aşıldığında serbest bırakılır. Modelden üretilen Blob seslerin eski temizleme davranışı korunur. Tekrar/durdurma/tamamlanma sonrası aynı oynatıcıyı kullanma, kelime takibi ve ön yükleme testleri geçti. Canlı tarayıcı ağı bu oturumda izlenmedi.


### On basamaklı tipografi
Tarihsel CSS içindeki 151 farklı boyut tanımı ortak rem ölçeğine bağlandı: 12/14/16/18/20/24/28/32/40/48. Navigasyon ve denetimler 16, ana açıklamalar 18, örnek/okuma cümleleri 20, başlıklar 24–32, çalışma kelimeleri 40–48 temel boyutundadır. Arayüz ve öğrenme metni ölçekleri korunur. Mobilde sayfa/kelime başlıkları bir basamak küçülür; uzun ayar düğmeleri esnek yüksekliktedir. Font seçimi, sayfa gezinme, kelime takibi ve kaynak tipografi kontrolleri geçti. Canlı görsel yerleşim doğrulanmadı.


## Kalite turu
Çevrimdışı hazır sırası, yedek/ölçek/font eşitleme, dar ekran kontrol sarması, dikte ses desteği, tek kelime kayıt eşleştirmesi ve animasyon tercihi düzeltildi. Kapsam ve test sınırları KALITE_KONTROLU.md içindedir.


### Onaylanan tüm ekran hizalaması
Ortak panel/başlık/denetim boşlukları quality-layout.css üzerinden eşitlendi. Tam ekran önceliği, mevcut tasarım ve renkler korundu; dar ekran ve büyük yazı için sarma korumaları sürdürüldü. Gezinme, ayarlar, font ve slider kontrolleri geçti.


### Onaylanan anlam/cümle hiyerarşisi
Türkçe kelime anlamı kart, tekrar ve yazım ekranlarında 24 temel boyutuna bağlandı. Örnek cümle 20, cümlenin Türkçe çevirisi 18 olarak korundu. Öğrenme metni ölçeği birlikte uygulanır; uzun anlamlar satıra sarılır.


### Sıcak krem tasarımının ilk aşaması
Onaylanan taslak gerçek kelime kartı ve ayarlara taşındı. Renkler theme-pair.css, ilk aşama bileşenleri friendly-stage-one.css, mevcut anlam düğümünün yerleşimi friendly-stage-one.js üzerinden yönetilir. Öğrenme verileri ve ses dosyaları korunur.


### Dostça tasarım — kalan mevcut ekranlar
Ortak friendly-design.css ana sayfa, test, okuma, kütüphane ve istatistikleri kapsar. Görsel durumların önceliği korundu; uygulama işlevleri değiştirilmedi.
