# Nur-i Kur'an v2

Bu prototip iPhone/Android tarayıcılarında çalışan, ana ekrana eklenebilir bir PWA'dır.

## V3 yenilikleri\n- Sureyi baştan sona ayetleri sırayla çalan oynatıcı.\n- Duraklatma, durdurma, ayet bazında dinleme ve ilerleme göstergesi.\n\n## V2 yenilikleri
- Sure başına ayet sesini oynatma kontrolleri.
- IndexedDB ile sure metni + Türkçe mealini cihazda saklama.
- 114 sureyi topluca çevrimdışı okumak için indirme akışı ve ilerleme göstergesi.
- Namaz vakitleri için Aladhan method 13 (Diyanet hesaplama yöntemi) seçimi.
- Tesbih sayacı, dualar, hadisler, yer imi ve kaldığın yer.

## Başlatma
HTTPS üzerinde yayınlayın. Yerel deneme için proje klasöründe `python -m http.server 8000` çalıştırıp `http://localhost:8000` adresini açın.

## Telefona ekleme
- iPhone: Safari > Paylaş > Ana Ekrana Ekle.
- Android: Chrome > Menü > Uygulamayı yükle / Ana ekrana ekle.

## Dürüst sınırlamalar
- Bu sürüm mağazaya yüklenmiş native iOS/Android uygulaması değildir; PWA prototipidir.
- İlk toplu sure indirmesi internet ister. 114 surenin metni ve meali IndexedDB'ye kaydedilir; ses dosyaları toplu indirilmez ve sesli dinleme internet ister.
- Kur'an metni, meal ve ses AlQuran Cloud API'den alınır. API edition erişimi, metin ve meal eşleşmesi yayın öncesi uzman kaynakla doğrulanmalıdır.
- Namaz vakitleri method 13 ile hesaplanır; resmî kullanımda Diyanet'in yerel takvimiyle tarih/tam saat kontrolü yapılmalıdır.
- Hadis metinleri yayımdan önce yetkin hadis kaynaklarıyla karşılaştırılmalıdır.
\nV3 sesli sure oynatma, ayet seslerini sırayla API'den çalar; çevrimdışı ses indirme henüz bu sürümde yoktur.\n