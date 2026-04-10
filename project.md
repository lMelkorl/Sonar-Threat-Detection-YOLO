# Sonar-Based Underwater Threat Detection System
## UATD Veri Seti ile Dalgıç ve Sualtı Hedef Tespiti

## Proje Amacı

Liman, tersane, deniz üssü ve kritik kıyı tesisleri; dalgıç sızması, sualtı sabotajı (limpet mayını, IED yerleştirme) ve insansız sualtı araçları (SDV, ROV) gibi asimetrik tehditlere karşı savunmasızdır. Bu tehditlere karşı geliştirilen **Dalgıç Tespit Sonarı (Diver Detection Sonar — DDS)** sistemleri, aktif sonar ile elde edilen akustik görüntüler üzerinden düşman unsurları tespit etmeyi, sınıflandırmayı ve takip etmeyi amaçlar.

Bu projenin amacı, açık kaynaklı **UATD (Underwater Acoustic Target Detection)** veri setini kullanarak, çok ışınlı ileri bakışlı sonar (MFLS) görüntülerinde derin öğrenme tabanlı nesne tespiti ve sınıflandırması yapan uçtan uca bir prototip geliştirmektir. Sistem; insan figürü (dalgıç), ROV, silindirik/küresel objeler ve diğer sualtı unsurlarını ayırt ederek operatöre anlamlı tehdit bilgisi sunmayı hedefler.

Proje, gerçek bir askeri DDS sisteminin mühendislik iş akışını — veri ön işleme, model eğitimi, değerlendirme, operatör arayüzü — açık kaynak araçlarla küçük ölçekte yeniden üretmeyi ve bu alandaki problemlere (sınıf dengesizliği, düşük sinyal-gürültü oranı, yanlış alarm yönetimi) pratik bir çözüm önerisi sunmayı amaçlamaktadır.

---

## Proje Mantığı

### 1. Problem Tanımı
Sualtı ortamında optik sensörler bulanıklık, düşük ışık ve kısa menzil nedeniyle yetersiz kalır. Akustik sensörler (sonar) ise yüzlerce metre menzilde çalışabilir ancak ürettikleri görüntüler; yüksek gürültü, düşük çözünürlük, deniz dibi yankıları (reverberation) ve gölge etkileri içerir. Bu durum, klasik görüntü işleme yöntemlerini yetersiz kılar ve derin öğrenme tabanlı yaklaşımları zorunlu hale getirir.

Temel zorluklar:
- Sonar görüntülerinde hedeflerin piksel sayısı az, kenarları bulanık
- Dalgıç ile balık sürüsü, şamandıra, kaya gibi hedefleri ayırt etmek güç (yanlış alarm problemi)
- Gerçek etiketli veri kıtlığı
- Sınıf dağılımı dengesiz

### 2. Çözüm Yaklaşımı
Proje, bu problemi bir **nesne tespiti (object detection)** görevi olarak modellemektedir. Girdi olarak Tritech Gemini 1200ik sonar ile toplanmış MFLS görüntüleri alınır; çıktı olarak her tehdit için sınırlayıcı kutu (bounding box), sınıf etiketi ve güven skoru üretilir.

### 3. Sistem Mimarisi

**Veri Katmanı:** UATD veri seti (9000+ görüntü, 10 sınıf) Pascal VOC formatındaki XML etiketlerden YOLO formatına dönüştürülür. Sınıflar tehdit önceliğine göre yeniden gruplanır (insan/ROV → yüksek tehdit; silindir/küp → düşük tehdit; diğer → nötr).

**Model Katmanı:** Transfer öğrenme ile önceden eğitilmiş bir YOLOv8 modeli sonar domeni üzerinde ince ayar yapılır. Optik görüntülerden gelen başlangıç ağırlıkları, az veriyle eğitimde yakınsamayı hızlandırır.

**Değerlendirme Katmanı:** mAP@0.5, precision, recall ve sınıf bazlı confusion matrix ile model başarımı ölçülür. Özellikle tehdit sınıfında yanlış negatif (missed detection) oranı kritik metriktir.

**Sunum Katmanı:** Streamlit tabanlı basit bir operatör arayüzü; sonar görüntüsünü girdi olarak alır, tespit sonuçlarını sınırlayıcı kutular ve tehdit seviyesi etiketleriyle görselleştirir. Gerçek bir DDS operatör konsolunun sadeleştirilmiş bir analoğudur.

### 4. Teknik Değer
Proje, savunma sanayiinde kullanılan sonar tabanlı tehdit tespit sistemlerinin temel bileşenlerini (sinyal işleme değil ama **akustik görüntü yorumlama**) açık kaynak araçlarla somutlaştırır. Veri işleme, transfer öğrenme, sınıf dengesizliğiyle mücadele, model değerlendirme ve demo sunumu gibi uçtan uca ML mühendisliği becerilerini tek bir iş akışında birleştirir.

### 5. Kapsam Dışı
Bu prototip; ham akustik sinyalden görüntü üretme (beamforming, matched filtering), gerçek zamanlı iz takibi (Kalman/JPDA) ve çok sensörlü veri füzyonu gibi ileri aşamaları içermez. Bu bileşenler, gerçek bir DDS sisteminde yer alır ancak kapsamı küçük tutmak için projede bilinçli olarak dışarıda bırakılmıştır. README'de "gelecek çalışmalar" bölümünde belirtilir.