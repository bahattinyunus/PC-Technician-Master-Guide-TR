# 🛠️ 2. Arıza Tespit Metodolojisi (Troubleshooting)

Hızlı ve doğru arıza tespiti (diagnosis), bir teknisyeni amatörden ayıran temel yetenektir.

## 2.1. POST (Power-On Self-Test)
Bilgisayar açıldığında donanımların kendi kendini test ettiği ilk aşamadır.
* **Debug LED:** Modern anakartlarda CPU, DRAM, VGA ve BOOT için ayrı ışıklar bulunur. Hangi ışık yanıyorsa sorun o parçadadır.
* **Beep Codes:** Eski anakartlarda hatayı belirten bip sesleri.
* **CMOS Reset:** BIOS ayarlarını sıfırlayarak açılmama sorunlarını giderme yöntemi.

## 2.2. Görüntü Sorunları
1. **Kablo Tespiti:** Ekran kartına mı yoksa anakarta mı takılı? (Harici kart varsa kartta olmalı).
2. **Çözünürlük/Refresh Rate:** Monitörün desteklemediği bir değerin Windows'tan zorlanması.
3. **Artefakt:** Görüntüde oluşan çizgiler/noktalar; genellikle VRAM ısınması veya bozulmasıdır.

## 2.3. Mavi Ekran (BSOD) Analizi
Mavi ekranlar can sıkıcı olsa da, aslında bize sorunun nerede olduğunu söyleyen hata mesajlarıdır.
* **BlueScreenView / WinDbg:** Minidump dosyalarını analiz ederek hangi `.sys` dosyasının (sürücünün) hataya neden olduğunu bulabilirsiniz.
* **Ortak Hatalar:** `MEMORY_MANAGEMENT` (RAM), `IRQL_NOT_LESS_OR_EQUAL` (Driver).

## 2.4. Kararlılık ve Stress Testleri
* **Prime95 (Small FFTs):** İşlemci ve VRM'i maksimum seviyede zorlar.
* **FurMark:** Ekran kartı stabilite testi.
* **OCCT:** Tüm sistemi test edebilen kapsamlı bir araç.

---
[README'ye Dön](../README.md)
