# Soru Takip — Bulut Destekli Otomatik Güncellenen GitHub Pages Paketi

Bu paketteki dosyaları GitHub depona **yalnızca 1 kez** yüklemen yeterlidir:
- `index.html` (Bulut Yükleyici — her açılışta Firebase'deki en güncel uygulama sürümünü otomatik çeker)
- `app_fallback.html` (İlk kurulum yedek sürümü)
- `version.json`, `manifest.json`, `icon.svg`, `.nojekyll`

Bundan sonra yeni bir özellik eklendiğinde GitHub'a tekrar dosya yüklemene gerek kalmaz: Öğretmen Paneli'ndeki **Bulut Bağlı → Bu Sürümü GitHub'a Buluttan Yayınla** butonuna 1 kez tıklaman yeterlidir; GitHub sayfan ve tüm öğrencilerin telefonları otomatik güncellenir.
