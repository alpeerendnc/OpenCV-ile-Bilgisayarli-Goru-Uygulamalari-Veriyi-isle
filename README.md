# OpenCV ile Bilgisayarlı Görü Uygulamaları: Veriyi İşle

OpenCV ve Python ile hazırlanmış, adım adım ilerleyen 23 uygulama. Proje; ortam kurulumundan başlayıp histogram, filtreleme, kenar algılama, morfoloji, nesne takibi ve KVKK maskelemeye, oradan da YOLOv8 ile gerçek zamanlı yol güvenliği analizine kadar gider. Her dosya tek bir konuyu ele alır ve bir öncekinin üzerine yeni bir kavram ekler.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-cv2-green)
![NumPy](https://img.shields.io/badge/NumPy-1.x-orange)
![YOLOv8](https://img.shields.io/badge/YOLOv8-ultralytics-purple)

## 📚 İçerik

### 1. Temeller (d00-d05)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d00_ortam-testi.py` | Ortam testi | Sürüm kontrolü, boş tuval, `circle`, `putText` |
| `d01_goruntu-okuma.py` | Görüntüyü tanı | `imread`, `shape`, `imshow`, `waitKey` |
| `d02_resim-ve-kamera.py` | Resim ve kamera | `VideoCapture`, `resize`, `flip`, fonksiyonlara bölme |
| `d03_roi-donme-zoom.py` | Kırp, döndür, yakınlaştır | ROI, `GaussianBlur`, `warpAffine`, dijital zoom |
| `d04_canli-filigran.py` | Canlı filigran | `cv2.add` ve NumPy taşması, `addWeighted` |
| `d05_video-kayit.py` | Video kaydı | `VideoWriter`, `Canny`, ilerleme çubuğu |

### 2. Histogram ve Kontrast (d06-d08)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d06_histogram.py` | Histogram analizi | `calcHist`, histogram çizimi, karanlık / parlak / düşük kontrast teşhisi |
| `d07_kontrast-gelistirme.py` | Kontrast geliştirme | Germe, `equalizeHist`, CLAHE, yerel ve global kontrast farkı, LAB + CLAHE ile renkli görüntü |
| `d08_canli-histogram.py` | Canlı histogram | Kameradan anlık histogram, işleme kipleri arasında geçiş |

### 3. Gürültü ve Filtreleme (d09-d10)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d09_gurultu-ve-filtreleme.py` | Gürültü ve filtre yarışı | Gaussian ve tuz-biber gürültü, ortalama / Gauss / medyan filtre, PSNR |
| `d10_canli-gurultu-temizleme.py` | Canlı gürültü temizleme | Bilateral filtre, keskinlik ölçümü (Laplacian), filtrenin sildiği detay, FPS |

### 4. Kenar Algılama ve Eşikleme (d11-d12)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d11_kenar-algilama.py` | Kenar algılama | Bulanıklaştırmanın etkisi, Sobel X/Y, Canny eşik değerleri |
| `d12_adaptif-esikleme.py` | Adaptif eşikleme | Sabit eşik, Otsu, `adaptiveThreshold` (Gaussian / Mean) |

### 5. Morfoloji ve Renk Maskesi (d13-d14)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d13_morfolojik-islemler.py` | Morfolojik işlemler | Aşınma, genişleme, açma, kapama, parça ve delik sayımı |
| `d14_renk-maskesi-morfoloji.py` | Renk maskesi | HSV `inRange`, kaydırıcılar, ekrandaki cismin rengini öğrenme, kırmızı için çift aralık |

### 6. Kontur ve Nesne Takibi (d15-d16)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d15_kontur-bounding-box-centroid.py` | Kontur analizi | `findContours`, `boundingRect`, `moments`, alan filtresi |
| `d16_nesne-takibi-cizgi-sayimi.py` | Nesne takibi ve çizgi sayımı | Merkez tabanlı izleyici, sabit kimlik, yörünge izi, çizgiyi geçen araç sayımı |

### 7. Uygulamalar (d17-d22)

| Dosya | Konu | Öne çıkan kavramlar |
|-------|------|---------------------|
| `d17_goruntu-isleme-atolye-arayuzu.py` | Atölye arayüzü | `customtkinter` kontrol paneli, video / kamera, güven eşiği, çizilebilir şerit bölgeleri, parlaklık ve kontrast, kayıt |
| `d18_kvkk-maskeleme.py` | KVKK maskeleme | Haar cascade ile yüz, plaka adayı bulma, bulanıklaştırma / mozaik / düz kapatma |
| `d19_su-ustu-hedef-tespiti.py` | Su üstü hedef tespiti | Su rengini öğrenme, parlama maskesi, ufuk çizgisi, MOG2 hareket maskesi, renk + hareket kesişimi |
| `d20_otonom-karar-destek-sistemi.py` | Otonom karar destek sistemi | Hedefe göre yön komutu, mesafe ve hız kestirimi, yasak bölge alarmı, telemetri kaydı |
| `d21_yolov8-canli-tespit.py` | YOLOv8 canlı tespit | Hazır model, güven eşiği deneyi, model boyutu ve hız kıyaslaması, trafik sınıfları |
| `d22_gercek-zamanli-yol-guvenligi-analizi.py` | Yol güvenliği analizi | YOLOv8 + ByteTrack, şerit poligonları, yoğunluk durumu, kare atlama, JSON rapor |

## 🎮 Kontroller

Kapanış için hepsinde `q` kullanılır (pencereyi kapatmak da olur).

| Dosya | Tuşlar |
|-------|--------|
| `d04` | `+` / `-` saydamlık, `w` / `s` parlaklık, `k` kare kaydet |
| `d08` | `o` orijinal, `g` germe, `e` eşitleme, `c` CLAHE |
| `d10` | `1`-`5` filtre seçimi, `+` / `-` çekirdek boyutu |
| `d12` | `w` / `s` sabit eşik, `e` / `d` blok boyutu, `r` / `f` C değeri, `m` yöntem |
| `d14` | `p` rengi öğren, `m` morfolojiyi aç / kapa, kaydırıcılarla HSV ayarı |
| `d18` | `y` yöntem değiştir, `i` kutuları göster / gizle, `s` kaydet |
| `d19` | `1` renk, `2` hareket, `3` kesişim, `o` su rengini yeniden öğren, `u` / `j` ufuk |
| `d21` | `+` / `-` güven eşiği, `t` sadece trafik sınıfları |
| `d22` | `a` / `z` kare atlama, `+` / `-` güven eşiği |

## 🗂️ Proje Yapısı

```
OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle/
├── d00_ortam-testi.py ... d22_gercek-zamanli-yol-guvenligi-analizi.py
├── resim/
│   └── resim.jpg                  # d01, d02
├── veri/
│   ├── resim/ornek.jpg            # d03, d07, d09, d11, d15
│   ├── resim/trafik.jpg           # d21 (isteğe bağlı)
│   ├── video/ornek.mp4            # kamera yoksa yedek video
│   ├── video/trafik.mp4           # d22
│   └── modeller/                  # d18 (isteğe bağlı Haar modeli)
├── ciktilar/                      # kayıtlar ve raporlar (otomatik oluşur)
├── requirements.txt
└── README.md
```

> Örnek görsel yoksa çoğu ders kendi ürettiği yapay görüntüyle çalışır. `d16`, `d19` ve `d20` varsayılan olarak yapay sahneyle çalışır, kamera gerekmez.

## ⚙️ Kurulum

```bash
git clone https://github.com/<kullanici-adi>/OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle.git
cd OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle

conda create -n opencv_env python=3.11
conda activate opencv_env
```

**Temel dersler (d00-d16, d18-d20):**

```bash
pip install opencv-python numpy matplotlib pillow
```

**Arayüz (d17):**

```bash
pip install customtkinter
```

**YOLOv8 dersleri (d21-d22):**

```bash
pip install ultralytics lap
```

> `ultralytics` PyTorch'u da kurar (yaklaşık 2 GB). İlk çalıştırmada `yolov8s.pt` modeli internetten indirilir.

Kurulumu test et:

```bash
python d00_ortam-testi.py
```

## ▶️ Kullanım

Dersleri sırayla çalıştır:

```bash
python d01_goruntu-okuma.py
python d06_histogram.py
python d12_adaptif-esikleme.py
python d22_gercek-zamanli-yol-guvenligi-analizi.py
```

- `d07` ve `d08`, `d06_histogram.py` dosyasını içe aktarır; üçü de aynı klasörde olmalı.
- `d18` ve `d21` açıldığında terminalden seçim ister (1 / 2 / 3).
- `d22` için `veri/video/trafik.mp4` dosyası yoksa kamerayı dener.

## 🔧 Sık Karşılaşılan Sorunlar

**`ModuleNotFoundError: No module named 'cv2'`**
Kodu çalıştıran Python ile paketi kurduğun Python farklıdır. `python -m pip install opencv-python` ile kur ve editörde doğru yorumlayıcıyı seç.

**NumPy sürüm uyumsuzluğu**
Anaconda'nın base ortamındaki bazı paketler NumPy 2.x ile uyumlu değildir. Ayrı bir sanal ortam kullanmak en temiz çözümdür.

**Kamera açılmıyor**
Kamerayı başka bir uygulama kullanıyor olabilir. `cv2.VideoCapture(0)` yerine `1` dene ya da `veri/video/ornek.mp4` dosyasını ekle.

**Video kaydedilemiyor**
`mp4v` yerine `XVID` kodeğini ve `.avi` uzantısını dene.

**`d18` yüzleri maskelemiyor**
Haar yüz modeli bulunamamıştır. `haarcascade_frontalface_default.xml` dosyasını `veri/modeller/` klasörüne koy. Plaka tespiti kesin sonuç vermez, "plaka adayı" bulur.

**`d21` / `d22` çok yavaş**
CPU'da YOLOv8 yavaş çalışır. `d22` içinde `a` tuşuyla kare atlamayı artır ya da `yolov8n.pt` gibi daha küçük bir model kullan.

## 🙏 Kaynak

Bu çalışmalar `@danismanliogrenme` workshop içeriği takip edilerek hazırlanmıştır.

## 👤 Yazar

**Alperen Dinç**
GitHub: [@kullanici-adi](https://github.com/kullanici-adi)
