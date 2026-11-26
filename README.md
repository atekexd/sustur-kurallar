# sustur-kurallar

Sustur iOS uygulamasının SMS filtre kuralları. Uygulama açılışta `kurallar.json` dosyasına bakar; `surum` değeri
cihazdakinden büyükse indirir ve filtreyi uygulama güncellemesi beklemeden yeniler.

- Dosyada yalnızca kelimeler, desenler ve puanlar var. Kullanıcı verisi yok.
- Mesajlar cihazdan çıkmaz; bu depo sadece kuralları dağıtır.

Bu dosyayı elle düzenleme. Kaynağı uygulama deposundaki `shared/kurallar.json`; testlerden geçince
`npm run kural-yayinla` buraya gönderir.
