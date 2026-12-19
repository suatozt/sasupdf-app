# SasuPDF

Tarayıcı içinde çalışan, **%100 yerel**, **sunucusuz**, mobil uyumlu ve PWA destekli PDF düzenleme uygulaması.

🔗 **Uygulamayı Aç:** https://sasupdfedit.vercel.app

---

## Neler Yapabilirsiniz?

- **PDF Sayfa Düzenleme:**
  - Sürükle-bırak veya sıra numarasıyla (**Şu Sıraya Taşı** / **Toplu Taşıma**) sayfa sıralama
  - Çoklu PDF birleştirme, araya PDF veya boş sayfa ekleme (başına, sonuna veya belirli bir sayfadan sonra)
  - Tekli/çoklu sayfa döndürme, silme, seçili sayfaları ayrı PDF olarak dışa aktarma
  - **Sayfaya Git** ile yüzlerce sayfalık belgelerde anında gezinme
  - Geri Al / İleri Al geçmişi

- **Sayfa İçeriği Düzenleyici (Kelime İşlemci & Baskı Araçları):**
  - Mevcut PDF metinlerini algılama ve yalnızca düzenlenen satırı orijinal yazı tipine sadık kalarak güncelleme
  - Yeni metin ekleme (`Arial`, `Calibri`, `Times New Roman`, `Georgia`, `Verdana`, `Trebuchet MS`, `Tahoma`, `Comic Sans MS`, `Impact`, `Courier New`), boyut (`4–72pt`), kalın/italik, renk ve arka plan dolgusu
  - **Bölge Seç & Taşı** ile sayfadaki herhangi bir soruyu, logoyu veya bölümü kesip başka bir yere taşıma
  - Baskı ve yayın şekilleri (boşluk silgisi, çerçeveli kutu, daire/elips, düz çizgi, ok)
  - Dışarıdan resim ekleme (`PNG`, `JPG`, `WebP`), panodan yapıştırma (`Ctrl+V`), ekrana **imza çizme** ve hazır kaşeler (`ONAYLANDI`, `TASLAK`, `GİZLİ`, `ÖRNEKTİR`)
  - Yakınlaştırma (Zoom), Çoğalt (`Ctrl+D`) ve akıllı hizalama kılavuzları

- **PDF Bölme, Kırpma, Standartlaştırma ve Sıkıştırma:**
  - Sayfa aralıklarına göre veya her sayfayı ayrı PDF olarak bölüp `.zip` indirme
  - Sayfa kenar boşluklarını görsel önizlemeyle kırpma (**Crop**)
  - Farklı boyutlardaki sayfaları tek tıkla **A4** boyutuna standartlaştırma
  - PDF dosya boyutunu küçültme (Dengeli / Maksimum sıkıştırma)

- **Görsel ↔ PDF Dönüştürme:**
  - JPG/PNG görselleri tek PDF belgesinde birleştirme
  - PDF sayfalarını yüksek çözünürlüklü PNG veya JPG olarak `.zip` indirme

- **Gizlilik ve Çevrimdışı Kullanım:**
  - Hiçbir dosya sunucuya yüklenmez; tüm işlemler kendi cihazınızda yerel olarak gerçekleşir.
  - **PWA** desteği sayesinde telefonunuza veya bilgisayarınıza uygulama gibi kurabilirsiniz.
  - `IndexedDB` otomatik taslak kaydı ile sayfa yenilense bile çalışmanız korunur.
