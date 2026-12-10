# Boykot

Hangi şirket neden boykot ediliyor, bunu kim söylüyor ve en son ne oldu? Bu site bu üç soruya kaynağıyla cevap vermek için yapılıyor.

Ekranda bir dünya küresi var. Şirketin merkezi ve faaliyet gösterdiği yerler küre üzerinde işaretli. Bir şirkete tıklayınca boykotun gerekçesini, olayların tarih sırasını, hangi markaların o şirkete ait olduğunu ve bilginin nereden geldiğini görüyorsunuz.

Site: https://yusufgunay-esq.github.io/boykot/

Yayındaki site canlıdır: 243 şirket kaydı, her biri en az bir açılabilen kaynağa dayanır. Haber akışı altı saatte bir tazelenir; sayfa veri işi bittiğinde yeniden yayınlanır.

## Kayıtlar nasıl seçiliyor

Bir şirketin listeye girmesi için açılabilen en az bir kaynak gerekiyor. Ana kaynak BDS hareketinin kendi yayımladığı listeler, UN OHCHR veritabanı ve ülke listeleri.

Haberler iki koşulu birlikte sağlarsa akışa girer: şirketin adı başlıkta geçmeli ve haber boykot, ambargo, divestman, protesto ya da askeri tedarik çerçevesinde olmalı. Böylece "Microsoft servisleri toparlandı" gibi şirketle ilgili ama boykotla ilgisiz haberler elenir. Kaynaklar: boykot odaklı bir Google News araması, BDS Movement, The Electronic Intifada, Middle East Eye, Al Jazeera ve GDELT (hız sınırı verirse). Ayrıca bir şirkete yedi günde en çok iki haber düşer; aynı gelişme on kaynakta çıksa da günlüğü doldurmaz.

Gerekçe yazılırken kaynağın söylediğinin ötesine geçilmiyor. "Şu şirket şunu yaptı" yerine "BDS'ye göre şu şirket şunu yaptı" gibi yazılıyor. Kaynağı açılmayan ya da doğrulanamayan kayıt siteye konmuyor.

Listeyi otomatik araçlar değiştirmiyor. Bir araç fark görürse issue açıyor, kararı bir insan veriyor.

## Bilgisayarda açmak

Derleme yok. Tarayıcı veri dosyalarını `fetch` ile okuduğu için dosyayı çift tıklayarak açmak yetmiyor, küçük bir sunucu gerekiyor:

```bash
python -m http.server 8080
```

Sonra tarayıcıda `http://localhost:8080` adresine gidin.

## Klasörler

```
index.html   site
yasal.html   yasal uyarı
404.html     bulunamayan sayfa
og.png       paylaşım kartı (1200×630, tasarim/og.html'den üretilir)
robots.txt   tarayıcı kuralları
sitemap.xml  site haritası
css/         renkler ve sayfa stili
js/          küre, ağ, paneller, i18n
data/        şirketler, haber akışı, arayüz metinleri
test/        npm test (ağsız)
tasarim/     tasarım prototipi ve paylaşım kartı
araclar/     veri toplama ve ekran görüntüsü betikleri
```

## Yanlış bir kayıt görürseniz

Issue açın, mümkünse kaynağını da ekleyin. Hatalı bilgi en kısa sürede düzeltilir ya da kaldırılır.

## Not

Site bilgi vermek için var. Alıntılanan haber ve listeler sahiplerine ait. Bu proje BDS hareketinin resmî bir parçası değil ve onunla bir bağı yok.

## Lisans

Tüm hakları saklıdır, ayrıntı [LICENSE](LICENSE) dosyasında. İzin alınarak kullanıldığında "Yusuf Günay" adının görünür bir yerde yazılması gerekiyor.

Yusuf Günay · https://github.com/yusufgunay-esq
