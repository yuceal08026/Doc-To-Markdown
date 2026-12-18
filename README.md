[README.md](https://github.com/user-attachments/files/36561828/README.md)
# DocToMD — Belgeden Markdown'a

Word (.docx), PDF ve EPUB dosyalarını tarayıcıda Markdown'a (.md) çeviren ücretsiz bir araç. Kurulum gerekmez ve dosyalarınız hiçbir sunucuya yüklenmez.

## Neden?

Yapay zekâ araçlarına (ChatGPT, Claude, Gemini vb.) belge verirken ham PDF ya da Word dosyası yerine sade Markdown metni vermek genellikle **daha az token** harcar. Ayrıca modelin metni daha düzgün anlamasını sağlar. Markdown çıktısı Obsidian ve Notion gibi not uygulamalarına aktarmak için de uygundur.

## Özellikler

- **Desteklenen biçimler:** .docx, .pdf, .epub, .txt, .md
- **Gizlilik:** Dönüştürme tamamen tarayıcınızda yapılır; dosyalar hiçbir yere gönderilmez.
- **Çoklu dosya:** Birden fazla dosyayı aynı anda sürükleyip bırakabilirsiniz.
- **Klasöre kaydetme:** Chrome ve Edge'de bir klasör seçip çıktıları doğrudan oraya kaydedebilirsiniz. Diğer tarayıcılarda dosyalar İndirilenler klasörüne iner.
- **PDF temizliği:** Başlıkları tespit eder, her sayfada tekrar eden üst/alt bilgileri (dergi adı, sayfa numarası) kaldırır, satır sonunda tireyle bölünmüş kelimeleri birleştirir.
- **Tablolar:** Word ve EPUB tabloları Markdown tablosuna çevrilir.
- **Token tahmini:** Her dosya için yaklaşık token sayısını gösterir.

## Nasıl kullanılır?

1. `index.html` dosyasını Chrome, Edge ya da Firefox'ta açın (ya da yayınlanan web adresine gidin).
2. Dosyalarınızı kutuya sürükleyin ya da tıklayıp seçin.
3. Önizlemeyi kontrol edin, **Kaydet** ya da **Kopyala** ile alın.

> **Not:** Instagram gibi uygulamaların içindeki tarayıcıda indirme çalışmayabilir. Bağlantıyı Chrome ya da Safari'de açın. En iyi deneyim için bilgisayardan kullanın.

## Bilinen sınırlamalar

- Taranmış (resim) PDF'lerde metin çıkarılamaz; OCR desteği henüz yok.
- Görseller çıktıya eklenmez, yerlerinde `*[görsel]*` yazar.
- Çok sütunlu PDF sayfalarında ve PDF tablolarında metin sırası karışabilir.
- DRM korumalı EPUB'lar ve parola korumalı PDF'ler okunamaz.
- Eski .doc biçimi desteklenmez; Word'de "Farklı Kaydet → .docx" yapın.
- Kütüphaneler CDN'den yüklendiği için ilk açılışta internet bağlantısı gerekir.

## Lisans

MIT. Ayrıntılar için `LICENSE` dosyasına bakın.

---

**English:** DocToMD is a free, private, in-browser converter from DOCX, PDF and EPUB to Markdown. Nothing is uploaded; everything runs locally in your browser. Useful for feeding documents to AI tools with fewer tokens.

Vera Robotik'ten ücretsiz bir araç.
