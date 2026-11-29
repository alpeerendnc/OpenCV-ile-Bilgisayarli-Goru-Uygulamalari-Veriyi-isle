# OpenCV ile Bilgisayarlı Görü Uygulamaları: Veriyi İşle

OpenCV ve Python ile hazırlanmış, ders ders ilerleyen bilgisayarlı görü uygulamaları. Her ders tek bir dosyadır ve bir önceki dersin üzerine yeni bir kavram ekler: ortam kurulumundan başlayıp görüntü okuma, kamera, kırpma/döndürme, filigran ve işlenmiş video kaydına kadar gider.

![Python](https://img.shields.io/badge/Python-3.11-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-cv2-green)
![NumPy](https://img.shields.io/badge/NumPy-1.x-orange)

## 📚 Dersler

| Ders | Dosya | Konu | Öne çıkan kavramlar |
|------|-------|------|---------------------|
| 0 | `d00_ortam-testi.py` | Ortam Testi | Sürüm kontrolü, boş tuval, `circle`, `putText` |
| 1 | `d01_goruntu-okuma.py` | Görüntüyü Tanı | `imread`, `shape`, `imshow`, `waitKey` |
| 2 | `d02_resim-ve-kamera.py` | Resim ve Kamera | `VideoCapture`, `resize`, `flip`, fonksiyonlara bölme |
| 3 | `d03_roi-donme-zoom.py` | Kırp, Döndür, Yakınlaştır | ROI, `GaussianBlur`, `warpAffine`, dijital zoom |
| 4 | `d04_canli-filigran.py` | Canlı Filigran | `cv2.add` ve NumPy farkı, `addWeighted`, klavye kontrolü |
| 5 | `d05_video-kayit.py` | Video Kaydı | `VideoWriter`, `Canny` kenar algılama, ilerleme çubuğu |

### Ders 0: Ortam Testi
Python, OpenCV, NumPy, Matplotlib ve Pillow sürümlerini yazdırır, siyah bir tuvale yeşil daire ve yazı çizip pencerede gösterir. Kurulumun doğru olduğunu anlamak için ilk çalıştırılacak dosyadır.

### Ders 1: Görüntüyü Tanı
`resim/resim.jpg` dosyasını okur. Dosya bulunamazsa turuncu dikdörtgen ve daireden oluşan örnek bir görsel üretir. Görselin boyutunu, yüksekliğini, genişliğini ve kanal sayısını yazdırır.

### Ders 2: Resim ve Kamera
Ders 1'deki kodu `resim_alma()` fonksiyonuna taşır ve `kamera_alma()` fonksiyonunu ekler. Kamera görüntüsü 400x300'e küçültülür, ayna etkisi için yatay çevrilir. `q` tuşuyla çıkılır.

### Ders 3: Kırp, Döndür, Yakınlaştır
Tek bir panelde dört işlemi gösterir:
1. ROI seçimi (ilgi alanını dikdörtgenle işaretleme)
2. Sadece ROI bölgesine bulanıklık uygulama
3. Görüntüyü 30° döndürme
4. 2x dijital zoom (merkezden kırpıp büyütme)

### Ders 4: Canlı Filigran
Önce 8 bitlik görüntülerde `250 + 20` işleminin NumPy'da taşıp başa döndüğünü (`14`), `cv2.add` ile ise 255'te doyduğunu gösterir. Sonra kameradan gelen görüntünün üzerine yarı saydam filigran ekler.

| Tuş | İşlev |
|-----|-------|
| `+` / `-` | Filigran saydamlığını artır / azalt |
| `w` / `s` | Parlaklığı artır / azalt |
| `k` | Kareyi `ciktilar/` klasörüne kaydet |
| `q` | Çıkış |

Filigran metnini `filigran_uret()` fonksiyonundan değiştirebilirsin.

### Ders 5: Video Kaydı
Kameradan (olmazsa `veri/video/ornek.mp4` dosyasından) görüntü alır, her kareye Canny kenar algılama uygulayıp kenarları yeşil renkte üst üste bindirir ve sonucu `ciktilar/islenmis_video.mp4` olarak kaydeder. Süre varsayılan olarak 10 saniyedir, `q` ile erken bitirilebilir. Terminalde ilerleme çubuğu görünür.

## 🗂️ Proje Yapısı

```
OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle/
├── d00_ortam-testi.py
├── d01_goruntu-okuma.py
├── d02_resim-ve-kamera.py
├── d03_roi-donme-zoom.py
├── d04_canli-filigran.py
├── d05_video-kayit.py
├── resim/
│   └── resim.jpg          # Ders 1 ve 2 için örnek görsel
├── veri/
│   ├── resim/ornek.jpg    # Ders 3 için örnek görsel
│   └── video/ornek.mp4    # Kamera yoksa Ders 4 ve 5 bu videoyu kullanır
├── ciktilar/              # Kaydedilen kareler ve videolar (otomatik oluşur)
├── requirements.txt
└── README.md
```

> Örnek görsel veya video yoksa Ders 1-3 otomatik olarak üretilmiş test görseliyle çalışır. Ders 4 ve 5 için kamera ya da `ornek.mp4` gerekir.

## ⚙️ Kurulum

```bash
git clone https://github.com/<kullanici-adi>/OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle.git
cd OpenCV-ile-Bilgisayarli-Goru-Uygulamalari-Veriyi-isle

conda create -n opencv_env python=3.11
conda activate opencv_env

pip install opencv-python numpy matplotlib pillow
```

Kurulumu test et:

```bash
python d00_ortam-testi.py
```

## ▶️ Kullanım

Dersleri sırayla çalıştır:

```bash
python d01_goruntu-okuma.py
python d02_resim-ve-kamera.py
python d03_roi-donme-zoom.py
python d04_canli-filigran.py
python d05_video-kayit.py
```

Görüntü pencerelerini kapatmak için pencere seçiliyken herhangi bir tuşa bas (kamera ve video derslerinde `q`).

## 🔧 Sık Karşılaşılan Sorunlar

**`ModuleNotFoundError: No module named 'cv2'`**
Kodu çalıştıran Python ile paketi kurduğun Python farklıdır. `python -m pip install opencv-python` ile kur ve editörde doğru yorumlayıcıyı seç.

**NumPy sürüm uyumsuzluğu**
Anaconda'nın base ortamındaki bazı paketler NumPy 2.x ile uyumlu değildir. Ayrı bir ortam kullanmak en temiz çözümdür.

**Kamera açılmıyor**
Kamerayı başka bir uygulama kullanıyor olabilir. `cv2.VideoCapture(0)` yerine `1` dene ya da `veri/video/ornek.mp4` dosyasını ekle.

**Video kaydedilemiyor**
Kodek sorunu olabilir. `mp4v` yerine `XVID` kodeğini ve `.avi` uzantısını dene.

## 🙏 Kaynak

Bu çalışmalar `@danismanliogrenme` workshop içeriği takip edilerek hazırlanmıştır.

## 👤 Yazar

**Alperen Dinç**
GitHub: [@alpeerendnc-Alperen DİNÇ](https://github.com/alpeerendnc)

