# HKPAS – Hastane Kalite ve Performans Analiz Sistemi

T.C. Sağlık Bakanlığı Sağlıkta Değerlendirme Standartları (SDS) ile uyumlu, tamamen tarayıcıda çalışan tek dosyalı kurumsal karar destek platformu.

**Uygulamayı aç:** https://yusuf61cemal.github.io/hkpas/

Yayın: GitHub Pages, `main` dalı, kök klasör (`/`).

## Kullanım
1. Adresi tarayıcıda (iPad'de Safari) açın.
2. Denemek için üst menüdeki **"3 Aylık Örnek (Demo) Veri Yükle"** düğmesine basın.
3. Kendi verileriniz için **Veri Yükleme Merkezi**'nden Excel/CSV, PDF veya Word dosyası yükleyin.

## Veri güvenliği
- Tüm hesaplamalar kullanıcının tarayıcısında yapılır; yüklenen veriler bu sunucuya veya başka bir yere gönderilmez.
- Veriler yalnızca o cihazdaki tarayıcıda (localStorage) saklanır. Cihazlar arası taşımak için **Raporlama & Yedekleme › JSON Dışa Aktar / İçe Aktar** kullanın.
- Hekim adları KVKK gereği anonim kodlara (Hekim-001…) dönüştürülür; eşleşme tablosu yalnızca yerel tarayıcıda tutulur.

## iPad notları
- Safari, siteyi uzun süre kullanmazsanız yerel verileri silebilir. Sayfayı **Paylaş › Ana Ekrana Ekle** ile ekleyin ve düzenli JSON yedeği alın.
- İndirilen Word tutanakları ve yedekler **Dosyalar › İndirilenler** klasörüne kaydedilir.
