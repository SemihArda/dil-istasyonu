# Kaynaklar ve güvenlik kontrolleri

Kesin güvenlik garantisi verilemez. Bu çalışma bağımsız bir güvenlik denetimi değildir.

## Kullanılan bileşenler

- Microsoft **onnxruntime-web 1.31.1**: resmî npm dağıtımı, yalnız WASM çalışma dosyaları kullanılır. Tam paket bilgisayara kurulmadı; npm kurulum betiği çalıştırılmadı.
- Supertone **Supertonic 3**: üreticinin Hugging Face deposundaki ONNX modelleri ve hazır ses profilleri.
- Supertone'nin arşivlenmiş kod deposundaki metin işleme ve sentez örneğinden uyarlanan kod. Depo arşivli olduğundan aktif bakım taahhüdü olduğu iddia edilmez.

İnceleme için indirilen Piper WebAssembly paketi kullanılmadı ve bu dağıtıma eklenmedi.

## Yapılan kontroller

- ONNX Runtime arşivinin SHA-512 özeti npm kayıt bilgisindeki `integrity` değeriyle eşleştirildi.
- Büyük model dosyalarının boyutları ve SHA-256 özetleri üreticinin sabit Hugging Face revizyonundaki LFS kayıtlarıyla eşleştirildi.
- Yerel dağıtımdaki her parçanın SHA-256 değeri, toplam model özeti ve HTTPS yüklemesi için SHA-384 SRI bilgisi kontrol edildi.
- OSV sorgusunda ONNX Runtime Web 1.31.1 için kayıtlı paket güvenlik açığı sonucu dönmedi. Bu sorgu bilinmeyen açıkları, tüm gömülü bağımlılıkları veya kötü niyetli kod bulunmadığını kanıtlamaz.
- Çalışan ses worker'ında HTTP/HTTPS `fetch`, XMLHttpRequest ve WebSocket kullanımı engellendi. ONNX verileri doğrudan bellekten verilir. Sayfa model parçalarını yalnız kendi paketinden / yayın adresinden yükler.
- Genel JavaScript `unsafe-eval` izni eklenmedi. WebAssembly için `wasm-unsafe-eval` ve yerel worker/modül adresleri için blob izni kullanılır.
- Gerçek WebAssembly motoruyla İngilizce, Almanca, Türkçe ses üretimi ve sentez sırasında iptal testi geçti.

Kriptografik bütünlük kontrolü dosyanın yayımlanan kaynağa uygunluğunu gösterir; kaynağın hatasız veya zararsız olduğuna dair sertifika değildir.
Canlı tarayıcı görünümü ve ses donanımı bu oturumda test edilmedi.

## Kaynak adresleri

- https://github.com/microsoft/onnxruntime
- https://registry.npmjs.org/onnxruntime-web/1.31.1
- https://huggingface.co/Supertone/supertonic-3
- https://github.com/supertone-oss-archive/supertonic
- https://api.osv.dev/v1/query

Sabit revizyonlar, dosya özetleri ve kontrol çıktıları `licenses/PROVENANCE.json` içinde bulunur.
Modelin OpenRAIL-M ve kodun MIT lisans metinleri aynı klasördedir.

## Gömülü Adobe Source fontları
Source Sans 3 ve Source Serif 4, Adobe'nin resmî GitHub depolarındaki sabit commitlerden alınan orijinal WOFF2 dosyalarıdır. SIL Open Font License 1.1 telif/lisans metinleri değiştirilmeden licenses/ içine eklenmiştir. Fontlar tek başına satılmaz; siteyle birlikte dağıtılır. Font dosyaları değiştirilmemiştir. Adobe aboneliği veya çevrimiçi Adobe Fonts hizmeti kullanılmaz. Dosya kökenleri ve SHA-256 değerleri licenses/FONT_PROVENANCE.json içindedir.


## Hazır kayıt üretimi ve yerel araçlar
4.736 kayıt üretmek için kullanılan onnxruntime-node 1.31.1 ve
onnxruntime-common 1.31.1 resmî npm paketleridir; arşiv SHA-512 değerleri
kayıt bütünlüğüyle eşleştirildi. Yerel onnxruntime.dll Microsoft Corporation
imzası geçerli olarak doğrulandı. NAudio 2.2.1 Core/Wasapi DLL'leri resmî
NuGet kaynaklarından alındı, SHA-512 paket özetleri katalogla eşleştirildi.
NAudio Windows Media Foundation ile MP3 kodlama için kullanıldı.
Bu yerel üretim araçları, Node.js ve DLL'ler ziyaretçiye dağıtılmaz.
Kurulum/lifecycle betiği çalıştırılmadı. Kodlama ve çıkarım yerel yapıldı.

İlk kısa yerel ONNX denemesinde varsayılan telemetri ayarı açıktı;
o denemede sıfır veri gönderildiği doğrulanamaz. Toplu üretim süreçlerinde
ORT_DISABLE_TELEMETRY=1 ayarlandı. Bu açıklama başlangıç denemesinin
sonradan yapılmamış sayıldığı anlamına gelmez.
Kaynak: https://github.com/microsoft/onnxruntime/blob/main/docs/Privacy.md
NAudio lisansı: https://github.com/naudio/NAudio/blob/release/2.x/license.txt

Atkinson Hyperlegible Next orijinal değişken TTF olarak gömülüdür;
OFL lisansı ve sabit kaynak/hash bilgileri licenses/ içinde korunur.
Ses/model/font için ücretli API veya Adobe aboneliği kullanılmaz.
Barındırma ve veri aktarım maliyetleri seçilen hizmete bağlıdır.


## Yerel kelime hizalama araçları
İngilizce için Xenova/wav2vec2-base-960h (Meta modelinin ONNX dönüşümü),
Almanca için Rafaelmstori/wav2vec2-base-german-cv9-onnx (Oliver Guhr modelinin
ONNX dönüşümü) kullanıldı. Model kartları temel model lisanslarını sırasıyla
Apache-2.0 ve MIT olarak bildirir. Bunlar siteyle dağıtılmaz; yalnız zaman
damgaları dağıtılır. Dosyalar sabit revizyonlardan alındı; ONNX SHA-256 değerleri
Hugging Face LFS özetleriyle, küçük dosyalar Git blob SHA-1 değerleriyle eşleşti.
Üçüncü taraf depo kodu veya kurulum betiği çalıştırılmadı; mevcut ONNX Runtime
üzerinden veri dosyaları açıldı. Telemetri ortam değişkeni süreçten önce kapatıldı.
Kaynaklar: https://huggingface.co/Xenova/wav2vec2-base-960h ve
https://huggingface.co/Rafaelmstori/wav2vec2-base-german-cv9-onnx
Sabit revizyonlar/hash bilgileri: licenses/ALIGNMENT_TOOL_PROVENANCE.json.
