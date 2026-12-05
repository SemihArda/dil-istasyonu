# Kalite kontrolü — 30 Ekim 2026

Yeni öğrenme özelliği eklenmeden mevcut akışlar düzeltildi.

## Düzeltilenler
- Çevrimdışı hazır durumu, ses dosyalarına ek olarak service worker ve ana sayfanın kaydını da bekler. Site kaydı başarısızsa seslerin geç tamamlanması başarı mesajı göstermez.
- Yedeklerden gelen arayüz ve kelime ölçekleri sliderların gerçek sınırlarına ve adımlarına uyar. Font seçici/önizleme geri yüklenen tercihle eşitlenir.
- 500 px altındaki ana menü iki sütuna geçer. Uzun dil etiketleri, sayfalama ve günlük hedef denetimleri satıra sığacak biçimde sarılabilir.
- Dikte sesleri sistem konuşma motoru bulunmasa da hazır MP3 oynatıcısını kullanabilir.
- Tek kelime tekrarında büyük harf ve son noktalama, mevcut kelime kaydının gereksiz yere yeniden üretilmesine yol açmaz. Diller ve ses profilleri ayrı tutulur.
- Animasyon tercihi kapalıyken kelime vurgusunun geçişi de kapanır.

## Doğrulananlar
- Güncel akışlar için 28 izole test dosyası geçti: gezinme, çalışma ve senaryo akışları, kayıt/ayarlar, diller, ses önbelleği/tekrar, kelime takibi, çevrimdışı kayıt, tema ve font kontrolleri.
- 27 temel tema metin/zemin çifti en az 4,5:1 kontrast koşulunu geçti.
- 4.736 MP3 dosyasının bütünlüğü, MPEG çerçeveleri ve 4.346 kelime/örnek eşleştirmesi doğrulandı.
- 3.002 kayıtta 29.112 kelime konumu ve zaman sırası doğrulandı.
- Statik HTML'de yinelenen kimlik, eksik label hedefi ve alt metni olmayan görsel bulunmadı.
- Çıktı JavaScript sözdizimi ve dağıtım ZIP bütünlüğü kontrol edildi.

## Test kapsamının sınırı
Kontroller kaynak, gerçek dosya envanteri ve izole DOM/oynatıcı/önbellek benzetimleriyle yapıldı. Bu turda canlı tarayıcı görünümü, gerçek HTTPS yayını, ekran okuyucu ve hoparlörden dinleme doğrulanmadı. Mobil düzen için CSS kuralları kontrol edildi; farklı cihazlarda görsel sonuç doğrulanmış sayılmaz. Otomatik kelime hizalamasında küçük sapmalar olabilir.

Eski ses motoruna ait test çalışma arşivine taşındı; güncel hazır kayıt oynatıcısı için test yazıldı. Tema testinin birleşik seçicileri okumaması düzeltildi. Bu test bakım değişiklikleri ürün hatası olarak sayılmadı.


## Onaylanan hizalama ve boşluk düzeni
Bilgisayarda tam ekran esas alınarak mevcut renk ve genel tasarım korundu. Mevcut sayfalarda dış çerçeve hizaları, masaüstünde 24 px / dar ekranda 16 px panel boşlukları, 16/12 px bölüm aralıkları ve 8 px kontrol grubu aralıkları ortaklaştırıldı. Düğmeler en az 44 px dokunma alanıyla metne göre uzayabilir. Başlık/açıklama aralıkları eşitlendi. Kaynak ve izole akış kontrolleri geçti; canlı görsel doğrulama yapılmadı.


## Onaylanan üç okunabilirlik düzeltmesi
Akıllı tekrarın Türkçe cümle çevirisi 18 temel boyutuna ve öğrenme metni ölçeğine bağlandı; kelime vurgusu span etiketleri bu kuralın dışında tutuldu. Türkçe kelime anlamı 24, kaynak örnek 20 kaldı. İstatistik işlem düğmesi ve grid sütunu aynı max(44px,2.75rem) ölçüsünü kullanır; sıfır iç boşlukla hizalanır. Kart/tekrar/okuma metinleri en fazla 70ch okuma genişliğine bağlandı; dış kart çerçevesi ve denetimler daraltılmadı. İstatistik, kelime takibi, sayfa kabuğu ve sözdizimi kontrolleri geçti; canlı görünüm doğrulanmadı.


## Üç ekran görüntüsüne göre onaylanan düzeltmeler
Ses çubuğu 680 px üst genişlik, 14 temel yazı boyutu ve fare kullanımında 36 px / dokunmatik kullanımda 44 px minimum düğmelerle kompaktlaştırıldı. Pasif Duraklat düğmesi gizlenir. Ayarlar içeriğinde eski drawer gölgesi ve font satırının ek sol girintisi kaldırıldı; üst ve yan boşluklar eşitlendi. Kart tamamlandığında dinleme/yıldız/öğrendim/tekrar çalışma denetimleri ve örnek/anlam kutuları gizlenir; yararlı Geri Al korunur. Bitiş başlığı küçültüldü ve yönlendirme gerçek Ayarlar → Kelime listesi yoluna güncellendi. Yeni kelimeye geçildiğinde hazır durum geri gelir. Kaynak/durum/oynatıcı/gezinme kontrolleri geçti; canlı görsel doğrulama yapılmadı.


## Tamamlanan seviyeyi tekrar çalış
Biten A1–C2 seviyelerinde ve tamamlanan tüm kelime grubunda tekrar düğmesi vardır. Tur ayrı bir sırayı kullanır; öğrendim listesi silinmez. Yanlış yanıtlanan kelime sıranın sonuna döner, doğru yanıtlanan turdan çıkar. Tur sonunda doğru/yanlış yanıt sayıları görünür. Geri Al tur sırasını ve tur sayacını geri yükler. Dil/seviye değişimi ve günlük oturumlar turdan ayrıdır. Tekrar turu sayfa belleğindedir; yenileme turu sıfırlar, öğrenilmiş kelimeler korunur. Altı seviye, dil/sayfa ayrımı, yanlış rotasyonu, tur özeti ve geri alma test edildi.


## Onaylanan çalışma düğmesi tepkileri
Öğrendim, tekrar sor ve seviye tekrar düğmelerinin eski mor boşta gölgesi ile hover sıfırlama kuralları çakışması giderildi. Boşta hafif, fareyle üzerine gelince tema vurgusundan daha belirgin gölge; basılıyken iç gölge uygulanır. Bir piksellik hareket yalnız animasyon tercihi açık, sistem hareket azaltma kapalıyken çalışır. Dokunmatik cihazda yapışan hover hareketi uygulanmaz; klavye odağı görünür kalır. Mevcut slider, tema, tekrar turu ve sözdizimi kontrolleri geçti. Canlı görsel doğrulama yapılmadı.


## Onaylanan sıcak krem tasarım — ilk aşama
Açık temanın ortak renkleri onaylanan krem/derin yeşil/kayısı paletine taşındı; koyu ve OLED tercihleri değiştirilmedi. Açık tema adı Sıcak krem oldu. Gerçek kelime kartı ve ayarlar için friendly-stage-one bileşen stilleri uygulandı; diğer çalışma ekranlarının düzeni bu aşamada yeniden tasarlanmadı. Varsayılan okul fontunda büyük kelime Source Sans 3 kullanır; diğer font tercihleri korunur. Mevcut anlam düğümü kelimenin altına taşındı; kimlikleri, anlamı açma davranışı ve dinleme kontrolleri değiştirilmedi. Kelime anlamı 24 / örnek 20 / çeviri 18 ölçeği sürer. 29 izole test, 27 metin/zemin kontrast kontrolü ve düğüm kimliği kontrolü geçti. Canlı görsel görünüm doğrulanmadı. Sıcak kremi görmek için Ayarlar → Görünüm → Sıcak krem seçilir; kullanıcının kayıtlı koyu teması zorla değiştirilmez.


## Onaylanan tasarımın diğer ekranlara taşınması
Ana sayfa, kelime/örnek testleri, okuma ve senaryolar, denemeler, kütüphane ve istatistikler aynı yüzey, köşe, kenarlık, yazı ve kontrol kurallarına bağlandı. İlk aşama CSS dosyası friendly-design.css olarak ortaklaştırıldı; ekran ekran yeni stil dosyaları eklenmedi. Doğru/yanlış ve seçili cevaplar genel seçenek görünümünün dışında tutularak durum renkleri korundu. Kelime testinin örnek cümlesi ve senaryo çevirisi mevcut öğrenme yazı ölçeğine bağlandı. Diğer font tercihleri, koyu/OLED temalar ve tüm öğrenme/ses işlevleri korunur. 29 izole test, ortak tipografi ve cevap-durumu kaynak kontrolleri, eş giriş HTML dosyaları ve JavaScript sözdizimi kontrolü geçti. Canlı görsel doğrulama yapılmadı.


## A1 baştan çalışma ve sözlük tema regresyonu
Seviye tekrar düğmesinin tüm kelimeler biliniyor/boş kart koşulları kaldırıldı. Kartlar sayfasında seçili A1–C2/ALL grubunun baştan çalışma düğmesi artık normal tur sırasında da görünür. Sayfa geçişi tamamlanınca görünürlük ayrıca yenilenir; başlangıç sırasındaki hazır olmayan modül çağrıları güvenli bir arayüz nesnesiyle önlenir. Tekrar sırası öğrenilmiş kelime kümesini silmez. Sözlük penceresi body altında olduğu için önceki panelin-alt-öğesi seçicisi pencerenin kendisini kapsamıyordu: zemin, başlık, sonuç satırları, alanlar ve Dinle düğmesi doğrudan tema değişkenlerine bağlandı. 29 izole test geçti; canlı görsel doğrulama yapılmadı.


## Soru sormadan tamamlanan tasarım/işlev kalite turu
A1 erişimi ve sözlük teması düzeltmelerine ek olarak başlıca düğmeler yerel çizgi ikonlarıyla tutarlılaştırıldı, çalışma pencereleri temaya bağlandı, hızlı çift tıklama/kart geçişi yarışı düzeltildi. 32 test dosyası ve yönlendirme+tekrar birleşik regresyonu geçti. Araştırma, kapsam ve sınırlar TASARIM_VE_KALITE_PLANI.md içindedir.


## Sözlük etkileşim ve erişilebilirlik kontrolü
Kelimeye bağlı konumlama, ekran kenarı sınırlaması, uzun içerik, Escape/IME ve sayfa geçişinde kapanma düzeltildi. Kart değişince eski sözlük temizlenir. Yıldız düğmesinin aria-pressed durumu çizim ve tıklama sırasında güncellenir. 33 izole test dosyası geçti; 3.002 kaydın 29.112 kelime zamanlaması, JavaScript sözdizimi ve 27 tema kontrast çifti kontrol edildi. Canlı tarayıcı/mobil görünüm ve gerçek ses dinleme bu turda doğrulanmadı.


## Kalıcı seçim, dar ekran ve pencere kısayolları
35 izole test dosyası geçti. Sözlük açıkken kart yanıt kısayolları engellenir; X ses durdurma çalışır. Tek theme-color etiketi ve ayar değişiminde renk eşitleme doğrulandı. Kalıcı menü alt çizgisi, 44 px alt menü hedefleri ve 600 px altında cümle/düğme satır ayrımı kaynak üzerinden kontrol edildi. Canlı tarayıcı ve telefon görünümü doğrulanmadı.


## Başlık ve dil bütünlüğü
Statik başlık/ayar etiketlerinin dekoratif önekleri sadeleştirildi; mevcut çeviriler eşlendi. Sayfa geçişlerinde belge başlığının Türkçeye dönmesi giderildi. 35 JavaScript dosyası ve ayrı Python dönüşüm testi geçti. Uzun ayar etiketleri sarılabilir, sayısal rozetler daralmaz. Kaynak ve izole durum doğrulaması yapıldı; canlı görsel doğrulama yapılmadı.


## Hareket tercihi ve bildirimler
Animasyon kapalıyken ve sistemin hareket azaltma tercihinde kart kaydırma/basılma efektleri ile 150 ms geçiş beklemesi kaldırıldı. Geçiş koruması, kartı açma ve normal animasyon davranışı gerçek derlenmiş fonksiyonlarla test edildi. Bildirimler tema değişkenlerine ve polite status bölgesine bağlandı. 35 JavaScript izole dosyası ve ayrı Python testi geçti; sözdizimi ve HTML kimlik/etiket kontrolleri geçti. Canlı tarayıcı/ekran okuyucu doğrulaması yapılmadı.
