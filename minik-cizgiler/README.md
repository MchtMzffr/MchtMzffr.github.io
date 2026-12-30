# Minik Çizgiler

4–6 yaş çocuklarının kendi kâğıtlarına çizebilmesi için Türkçe, adım adım çizim atölyesi.

## Hayvan çizim akışı
20 hayvan: kedi, köpek, balık, tavşan, aslan, fil, kuş, kaplumbağa, kelebek, ayı, tilki, zürafa, at, baykuş, penguen, balina, ahtapot, kurbağa, salyangoz ve maymun.

Hayvan koleksiyonu arama alanı ve yaşam alanı filtreleriyle gezilebilir. Her kartta hayvanın adı ve kategorisi görünür. Çizim ekranında adım başlığı ve çocuklara yönelik kısa yönerge sürekli görünür; Türkçe sesli anlatım, tekrar ve hız kontrolleri kullanılabilir.

Her hayvan aynı yedi aşamayı izler:
1. Ana gövde formu
2. Baş ve ayırt edici uzuvlar
3. Bacaklar, yüzgeçler, kanatlar veya kuyruk gibi ek parçalar
4. Yüz ve temel anatomi ayrıntıları
5. Doku ve küçük çizgiler
6. Gölgelendirme
7. Renklendirme

Çizim aşamalarında kullanılan vektör yolları bitmiş çizimin de kaynağıdır. Böylece final görselindeki konturlar, önceki adımlarda öğretilen konturlardan türetilir; ayrı bir ikinci çizim kopyası kullanılmaz.

## Çalıştırma
GitHub Pages: `/minik-cizgiler/`. Harici JavaScript bağımlılığı veya derleme adımı yoktur. Çizimler SVG yollarıyla oluşturulur; ayrıca bir oyun/çizim motoru gerekmez. Uygulama PWA olarak çevrimdışı açılabilir.

## Doğrulama ve sınırlar
- Her hayvan 5 çizim, 1 gölgelendirme ve 1 renklendirme adımından oluşur.
- Her hayvanın son görselindeki SVG yol sayısı, öğretilen adımlardaki yol sayısıyla eşleşir.
- Gölge aşaması ile renk aşaması ayrı adımlardır; bitmiş görselde gölge korunur.
- Bu otomatik kontroller anatomik doğruluğu veya çocukların kâğıt üzerindeki çizim başarısını kanıtlamaz. Bunlar için çizim uzmanı incelemesi ve 4–6 yaş çocuklarla gözlemli kullanılabilirlik testi gerekir.
- Uygulama çocuğun kâğıt üzerindeki çizimini kamera ile doğrulamaz.
- Türkçe ses kalitesi cihazda kurulu tarayıcı/işletim sistemi seslerine bağlıdır.


## Telefon ve tablet ana ekranına ekleme

Uygulama HTTPS üzerinden açıldığında ana ekrana eklenebilir ve PWA olarak bağımsız pencerede çalışır.

### iPhone / iPad
1. Uygulamayı Safari'de açın: https://mchtmzffr.github.io/minik-cizgiler/
2. Paylaş düğmesine dokunun.
3. **Ana Ekrana Ekle** seçeneğini seçin.
4. **Ekle** ile onaylayın.

### Android telefon / tablet
1. Uygulamayı Chrome'da açın.
2. Tarayıcı menüsünden **Uygulamayı yükle** veya **Ana ekrana ekle** seçeneğini seçin.
3. Onaylayın.

İlk açılışta uygulama kabuğu önbelleğe alınır; daha sonra internet bağlantısı kesilse de ana çizim ekranı açılabilir. İlk kurulum ve önbellek oluşturma için internet bağlantısı gerekir.
