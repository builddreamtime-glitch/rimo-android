# Asistan Rimo Android

Bu proje, mevcut Base44 web uygulamanızı Android WebView içinde açan ince bir Android kabuğudur.

- Web adresi: https://agile-cross-sync-pro.base44.app/
- Android paket kimliği: com.builddreamtimeglitch.rimo
- Hedef API: 36 (Google Play'in 31 Ağustos 2026'dan itibaren yeni uygulamalar için istediği seviye)

## Derleme
GitHub Actions, debug APK ve imzasız release AAB üretir.

Önemli: Google Play'e yüklemek için AAB'nin uygulama imzalama anahtarıyla imzalanması gerekir. Bu ilk derleme imzasız AAB üretir; imzalama anahtarını güvenli şekilde kurduktan sonra iş akışını imzalı AAB üretecek şekilde tamamlayacağız.

Bu proje Base44 uygulamasının kaynak kodunu kopyalamaz; mevcut web uygulamasını WebView ile açar. Uygulamanın çalışması için internet ve Base44 adresinin erişilebilir olması gerekir.
