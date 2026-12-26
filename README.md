# knn_ogrenci_siniflandirma
Python, NumPy ve scikit-learn ile KNN (K-En Yakın Komşu) algoritması kullanarak öğrenci başarı/devamsızlık sınıflandırması
# KNN Öğrenci Sınıflandırma (K-Nearest Neighbors)

Bu proje, Python, **NumPy** ve **scikit-learn** kullanarak **K-En Yakın Komşu (KNN)** algoritması ile öğrencilerin çalışma süresi ve devamsızlık verilerine göre dersten geçme/kalma durumunu tahmin eder.

## Kullanılan Veri ve Özellikler
* **Öznitelikler (X):**
  * **Çalışma süresi (saat)**
  * **Devamsızlık (gün)**
* **Hedef Değişken (Y):** 1 = Geçti, 0 = Kaldı

## Uygulanan Adımlar
1. Öznitelik ve etiket matrisleri NumPy dizisi olarak oluşturuldu.
2. KNN mesafe tabanlı bir algoritma olduğu için StandardScaler ile öznitelikler aynı ölçeğe getirildi (fit_transform eğitim verisine, transform yeni veriye uygulandı).
3. KNeighborsClassifier(n_neighbors=3) modeli eğitildi.
4. Yeni bir öğrenci ([7 saat çalışma, 5 gün devamsızlık]) için sınıf tahmini ve sınıf olasılıkları (predict_proba) hesaplandı.

## Nasıl Çalıştırılır?
Python 3 ile numpy ve scikit-learn kurulu bir ortamda terminalde şu komutu çalıştırabilirsiniz:

```bash
python knn_ogrenci_siniflandirma.py
