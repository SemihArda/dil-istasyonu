# Dil İstasyonu — tasarım ve kalite planı
1 Kasım 2026

## Güncel tasarım
Dinle ve Yaz ekranı ince bölücüler, Source Serif 4 başlıkları ve gömülü Ubuntu Mono teknik etiketleriyle düzenlendi. Yanlış yazımda karakterler, cümle diktesinde sözcükler hizalanıyor. Silinen kısımlar − ve del, beklenen kısımlar + ve ins ile işaretleniyor. Cümle farkı yazılı metne dayanıyor.

Dinle ve Yaz'da Enter kontrol eder. Shift+Enter sonraki kelimeyi açar. Ctrl+Enter ve macOS'ta ⌘+Enter referans sesi tekrar çalar. IME yazımı sırasında kısayollar çalışmaz. Klavye odağı 2 px çizgiyle gösterilir. begin ve bleiben için yanıt sonrası kaynaklı edebi alıntılar var. [Carroll](https://www.gutenberg.org/cache/epub/11/pg11-images.html) · [Goethe](https://de.wikisource.org/wiki/Erlk%C3%B6nig)

37 JavaScript test dosyası ve 36 kontrast çifti geçti. Canlı tarayıcı görünümü doğrulanmadı. Ubuntu Mono 0.80 lisansı çevrimdışı pakette yer alıyor. [Canonical yazı tipi lisansı](https://canonical.com/legal/font-licence)

### Önceki dil laboratuvarı düzeni
Dil laboratuvarı sürümünde arşiv kâğıdı ve mat grafit, yarış yeşili vurgu ile kullanılıyor. Çeviri açıldığında örnek cümle ve okuma parçası, geniş ekranda kaynak ve Türkçe çeviri olarak iki sütuna ayrılıyor. Dar ekran tek sütun kullanıyor.

Yerel Piper/eSpeak fonetik aracıyla 1.079 İngilizce ve 1.093 Almanca başlık için otomatik IPA üretildi. İngilizce için en-US, Almanca için de fonetik profili kullanıldı. Sonradan eklenen ve tabloda olmayan kelimelerde alan gizlenir. Sözlük çekimli eşleşmenin madde başını gösterir. Köken notları answer, Antwort ve antworten ile sınırlıdır. [Merriam-Webster](https://www.merriam-webster.com/dictionary/answer) · [Duden Antwort](https://www.duden.de/rechtschreibung/Antwort) · [Duden antworten](https://www.duden.de/rechtschreibung/antworten)

Ses laboratuvarı 0,75× referans ses, en çok 15 saniyelik mikrofon kaydı, gerçek giriş seviyesine bağlı dBFS göstergesi ve kayıt dinletme sunuyor. Kayıt geçici bellekte tutulur. Telaffuz puanı ve formant karşılaştırması için doğrulanmış analiz yok. 36 izole test dosyası geçti. Tarayıcı görünümü ve gerçek cihaz mikrofonu bu turda doğrulanmadı.

### Önceki Swiss Style düzeni
Swiss Style düzeninde kemik ve grafit mat zeminler, 1 px bölücüler ve yalnızca ana çalışma eylemlerinde turuncu kullanılıyor. Pafta satırı gerçek gezinme bölümünü ve dosya veya HTTPS açılışını gösteriyor. Klavye rehberi gerçek kısayolları kbd öğeleriyle gösteriyor. Düğmeler 4 px köşe, 1 px iç kontur ve basıldığında 1 px hareket kullanıyor. Eski ızgara tercihi düz zemine geçiyor.

Tailwind v4 girdisi work/station-tailwind.css dosyasında. Bu ortamda paket deposu çözümlenemediği için Tailwind çıktısı derlenemedi. Yerel HTML aynı sınıfların yerel CSS karşılıklarıyla çalışıyor. 35 izole JavaScript test dosyası ve 30 renk çifti geçti. Canlı görünüm doğrulanmadı.

### Önceki editoryal düzen
Kâğıt ve grafit yüzeyler, derin yeşil vurgu ve ince bölücüler Dil İstasyonu'nun editoryal düzenini oluşturuyor. Ana sayfa günlük çalışmaya başlama eylemini solda, hedef ve oturum planını sağda gösteriyor. Dar ekranda bu bölümler sıralanıyor. Kısayollar bölücülü satırlar hâlinde, kelime kartı da sol hizalı bir okuma alanı olarak düzenlendi.

Başlıklarda gömülü Source Serif 4, varsayılan gövdede Source Sans 3 kullanılıyor. Sayaçlar ve etiketler sistemdeki Cascadia Mono veya Consolas'ı kullanıyor. Ambient ve Soft Gradient ayarları kaldırıldı. Eski kayıtları olan tarayıcılar düz zemini açıyor. Açılış süslemesi ve ekran giriş animasyonu kaldırıldı.

35 izole JavaScript test dosyası geçti. Kontrast denetimi üç temanın 27 renk çiftini kapsıyor. Eski arka plan tercihlerinin düz zemine geçişi de test edildi. Canlı tarayıcı ve telefon görünümü doğrulanmadı.

## Araştırmadan alınan kararlar
- Ortak renkler, ölçüler, ikonlar ve durumlar: https://www.nngroup.com/articles/consistency-and-standards/
- Gereksiz görsel çeşitliliği azaltma ve gerekli işlevleri görünür tutma: https://www.nngroup.com/articles/aesthetic-minimalist-design/
- Kullanıcı tercihine göre hareketleri kaldırma: https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html
- Etkileşimde gereksiz bekleme oluşturmama: https://www.nngroup.com/articles/response-times-3-important-limits/
- Kontrast, hedef alanı ve düğme durumları: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html ve https://www.w3.org/WAI/ARIA/apg/patterns/button/

## Uygulanan plan
1. Ortak tasarım: Ana sayfa, çalışma ekranları, ayarlar, kütüphane, istatistikler ve body altındaki sözlük/çalışma pencereleri ortak yüzey ve metin renklerini kullanır. Kelime anlamı 24, örnek 20, çeviri 18 temel boyutundadır; kullanıcının büyütme ve font tercihleri korunur. Başlıklardaki dekoratif emoji önekleri sadeleştirildi; sade metinler mevcut TR/EN/DE çevirilerine bağlandı. Doğru/yanlış ve seçili cevap renkleri korundu.
2. Düzen: Ortak panel boşlukları ve düğme ölçüleri, uzun ayar etiketlerinin sarılması, daralmayan değer rozetleri, en fazla 70ch öğrenme metni, dar ekranda cümle/dinleme düğmesinin ayrı satırları ve kalıcı seçili menü işareti uygulandı.
3. Öğrenme akışı: A1–C2 baştan çalışma Kartlar sayfasında erişilebilir; öğrenilmiş kelimeleri silmez. Yanlışlar tur sonuna döner, geri alma çalışır. Sayfa geçişi sonrası görünürlük yenilenir. Hızlı ikinci tıklamanın görünmeyen kelimeyi işaretlemesi ve eski zamanlayıcının yeni kartı ezmesi engellendi.
4. Sözlük: Temaya uyan kök yüzey, gerçek tıklanan kelimeye bağlanma, ekran sınırları, uzun içerikte kaydırma, kart/sayfa değişiminde ve Escape ile kapanma. Sözlük açıkken arkadaki karta yanıt kısayolları engellenir; X ile sesi durdurma korunur.
5. Etkileşim: Öğrendim/Tekrar çalış için tutarlı normal, hover, basılı ve odak durumları. Animasyon kapalıysa veya sistem hareket azaltmayı istiyorsa kartın kayma/basılma hareketi ve 150 ms geçiş beklemesi uygulanmaz. Asenkron kart geçişi koruması sürer. Bildirimler temaya uyar ve odağı değiştirmeden status bölgesiyle bildirilir.
6. Dil ve tarayıcı: Sayfa yönlendirmesi belge başlığını arayüz diline göre yazar. Tek theme-color etiketi ayar yükleme/tema değişiminde güncellenir; manifest varsayılan sıcak kremi kullanır.

## Son doğrulama
- 35 JavaScript izole test dosyası geçti. Kapsam: gerçek derlenmiş kart yükleyici/yanıt/kısayol fonksiyonları, yönlendirme ve seviye tekrarı birlikte, dil/seviye ayrımı, geri alma, ses/önbellek, kelime takibi, çeviriler, ayarlar, tema ve bildirim kaynak kuralları.
- Ayrı Python başlık dönüşüm testi geçti: script/stil/öğrenme içeriği ve anlamlı bayrak korunur; dönüşüm yinelenebilirdir.
- 27 temel tema metin/zemin kontrast çifti en az 4,5:1 oranını sağladı.
- JavaScript sözdizimi, tekil HTML kimlikleri, label hedefleri ve iki giriş HTML dosyasının eşitliği kontrol edildi.
- Önceki turda 3.002 kayıttaki 29.112 kelime zamanlaması yeniden doğrulandı; bu turda ses dosyaları değiştirilmedi.
- Dağıtım ZIP dosyası üretiminde CRC, içerik sayıları ve giriş dosyası özeti doğrulanır.

## Doğrulanmayanlar
Canlı tarayıcı yerleşimi, gerçek telefon, ekran okuyucu ve hoparlörden dinleme bu turda doğrulanmadı. DOM, oynatıcı ve önbellek testlerinde benzetimler vardır. Statik stil kontrolleri gerçek boyut/taşma ölçümü değildir. Sonuçlar tam WCAG uyumluluğu veya sıfır hata garantisi sayılmaz.

## Görsel referansların uygulanması — 9 Kasım 2026

1. Krem zemin geniş yüzeylerde, panel rengi kart ve menülerde kullanıldı. Kayar menü işareti yumuşak seçim rengine geçti. Dolu vurgu rengi ana eylemlerde daha belirgin kaldı. 60–30–10 görsel hiyerarşi için kullanıldı.
2. Ana başlıklar masaüstünde 40 ve dar ekranda 32 taban ölçeğini kullanıyor. Açıklamalar 16 taban ölçeğinde, 1,6 satır yüksekliğinde ve en fazla 65ch genişliğinde. Mevcut yazı ölçeği uygulanmaya devam ediyor.
3. Ana sayfa ve üst çubuk 8, 16 ve 24 px boşluklarla düzenlendi. Üst menü 1040 px ve altında ikinci satıra geçiyor, 500 px ve altında iki sütun kullanıyor.
4. Ana gezinme hedefleri için 44 px yükseklik, dokunmatik kullanımda seçili temel kontroller için 48 px hedef uygulandı. Üç temada 27 metin ve zemin rengi çifti kaynak değerleri üzerinden 4,5:1 eşiğiyle karşılaştırıldı. [W3C kontrast ölçütü](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
5. 35 JavaScript test dosyası ve Python başlık kontrolü geçti. Canlı tarayıcı ve cihaz ölçümü bu turda yapılmadı.
