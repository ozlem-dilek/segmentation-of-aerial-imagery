# U-Net Tabanlı Aerial Görüntü Segmentasyonu

Bu proje, U-Net mimarisiyle hava fotoğraflarındaki yapı ve alanları otomatik olarak belirlemek için hazırlanmış bir semantic segmentation uygulamasıdır. 

## İçeriğin Özeti

- Veri hazırlama script’i: Görseller ve maskeleri 128×128 piksel boyutuna getirir, maskeleri binarize eder.
- Model tanımı: U-Net encoder–decoder mimarisi.
- Eğitim betiği: Eğitim–doğrulama ayrımı, model derleme, eğitim döngüsü, metrik grafikleri ve örnek tahminler.
- Çıktılar: En iyi model ağırlıkları (`unet_best_model.h5`) ve eğitim grafikleri.

## Veri Seti
- Veri Seti: https://www.kaggle.com/datasets/humansintheloop/semantic-segmentation-of-aerial-imagery
- Dizim: Her bir 'Tile' klasöründe `images/` ve `masks/` alt klasörleri bulunur.
- Görseller `.jpg`, maskeler `.png` formatındadır.
- Maskeler gri seviyeli olup 0/1 değerlerine eşiklenir (piksel > 128 → 1).

## Model Mimarisi

- 4 seviyeli encoder–decoder simetrisine sahip klasik U-Net.
- Her seviyede iki adet 3×3 konvolüsyon + ReLU, ardından maksimum havuzlama.
- Decoder kısmında `Conv2DTranspose` katmanlarıyla upsampling ve skip connection birleşimleri.
- Çıkış katmanı 1 kanallı sigmoid; kayıp fonksiyonu `binary_crossentropy`.
- Optimizasyon `Adam (lr=1e-4)` ile yapılır; metrik olarak accuracy takip edilir.
- Callback’ler: `ModelCheckpoint`, `ReduceLROnPlateau`, `EarlyStopping`.

## Eğitim Kurulumu

1. Veri setini `data/` benzeri bir kök dizine çıkarın; proje betiğinde yolunu güncelleyin.
2. Sanal ortam oluşturup bağımlılıkları kurun:
   ```
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Eğitim betiğini çalıştırın:
   ```
   python train_unet.py
   ```
4. Eğitim sürecinden sonra:
   - En iyi ağırlıklar `unet_best_model.h5` olarak kaydedilir.
   - `metrics.png` gibi grafikler loss/accuracy eğilimlerini gösterir.
   - `predictions/` klasöründe örnek giriş-gerçek-tahmin üçlüleri yer alır (betik bu klasörü oluşturacak şekilde düzenlenmiştir).

## Tahmin Fonksiyonu

- `show_preds(idx)` fonksiyonu doğrulama setinden bir örnek seçip giriş görüntüsü, gerçek maske ve tahmini yan yana gösterir.
- Eşik değeri varsayılan olarak 0.4’tür; farklı IoU hedefleri için değiştirilebilir.

## Gelecek Geliştirmeler

- Veri artırma (flip, rotate, random crop) ile overfitting azaltılabilir.
- Dice veya IoU tabanlı kayıp fonksiyonları (ör. `BinaryCrossentropy + DiceLoss`) denendiğinde daha yüksek doğruluk elde edilebilir.
- Çok sınıflı maskeler için çıkış kanal sayısı artırılabilir.
- Model TF SavedModel veya ONNX formatlarına çevrilerek servis edilebilir.

## Lisans ve Kullanım

Proje eğitim ve araştırma amaçlıdır.

