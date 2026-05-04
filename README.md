# Skin Cancer AI Mobile App

Bu proje, TÜBİTAK 2209-A tarafından desteklenen ve cilt kanserinin erken teşhisi amacıyla geliştirilen yapay zekâ destekli bir mobil uygulama sistemidir.

## 📄 Proje Hakkında

Proje kapsamında, cilt lezyonlarının görüntüleri analiz edilerek zararlı (malignant) veya zararsız (benign) olarak sınıflandırılması amaçlanmıştır. Bu süreçte derin öğrenme yöntemleri (CNN ve YOLO) kullanılmıştır.

Sonuç raporuna göre geliştirilen model yaklaşık %89 doğruluk oranına ulaşmıştır. :contentReference[oaicite:0]{index=0}  

Ayrıca sistem, mobil uygulama + yapay zekâ modeli + bulut tabanlı yapı şeklinde tasarlanmıştır. :contentReference[oaicite:1]{index=1}  

---

## 📂 Branch Yapısı

Bu repoda farklı bileşenler branch'lere ayrılmıştır:

### 🔹 main
- Proje raporları burada bulunmaktadır
- TÜBİTAK 2209-A araştırma önerisi ve sonuç raporu yer alır

### 🔹 mobile
- Mobil uygulamaya ait kodlar bu branch içindedir
- Kullanıcılar buradan fotoğraf çekip sisteme yükleme işlemini gerçekleştirir

### 🔹 ai-model
- Yapay zekâ modeline ait kodlar bu branch içindedir
- CNN ve YOLO tabanlı görüntü işleme algoritmaları burada geliştirilmiştir

---

## ⚙️ Sistem Çalışma Mantığı

Sistem aşağıdaki şekilde çalışır:

1. Kullanıcı mobil uygulama üzerinden fotoğraf çeker  
2. Görüntü yapay zekâ modeline gönderilir  
3. Model görüntüyü analiz eder  
4. Sonuç kullanıcıya geri gönderilir  

Bu yapı sayesinde erken teşhis süreci desteklenmektedir. :contentReference[oaicite:2]{index=2}  

---

## 🎯 Projenin Amacı

- Erken teşhisi kolaylaştırmak  
- Sağlık hizmetlerine erişimi artırmak  
- Yapay zekâ ile hızlı analiz sağlamak  

Özellikle kırsal bölgelerde sağlık hizmetlerine erişimi kolaylaştırmayı hedeflemektedir. :contentReference[oaicite:3]{index=3}  

---

## 🧠 Kullanılan Teknolojiler

- Python  
- TensorFlow / Keras  
- CNN (Convolutional Neural Networks)  
- YOLO (Object Detection)  
- Flutter (Mobil uygulama)  

---

## 📌 Not

Bu proje TÜBİTAK 2209-A kapsamında geliştirilmiştir.
