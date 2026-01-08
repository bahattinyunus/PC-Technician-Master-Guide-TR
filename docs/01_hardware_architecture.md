# 🔍 1. Donanım Mimarisi ve Bileşenler

Bilgisayar teknisyenliği, sadece parça değiştirmek değil, bu parçaların birbirleriyle nasıl bir uyum içinde çalıştığını anlamaktır.

## 1.1. Anakart (Mainboard)
Anakart, tüm bileşenlerin iletişim kurduğu merkezi sinir sistemidir.
* **VRM (Voltage Regulator Module):** İşlemciye gelen yüksek voltajı düşürerek kararlı hale getiren devredir. Faz sayısı ve kullanılan kapasitör kalitesi, anakartın ömrünü ve performansını belirler.
* **Chipset (Yonga Seti):** Veri akışını yönetir (PCIe hatları, USB portları vb.).
* **Bus (Veriyolu):** Bilginin bileşenler arasında taşındığı yollardır (PCI Express, SATA).

## 1.2. İşlemci (CPU)
* **TDP (Thermal Design Power):** İşlemcinin ürettiği maksimum ısı miktarı. Soğutucu seçiminde kritiktir.
* **Architecture:** Saat hızı (GHz) her şey değildir; mimari ve IPC (döngü başına komut) performansı daha kritiktir.
* **Socket:** LGA vs PGA farklarını bilmek, fiziksel montajda hataları önler.

## 1.3. Bellek (RAM)
* **XMP/EXPO:** Belleklerin vaat edilen hızlarda çalışması için anakarttan açılması gereken profillerdir.
* **Dual Channel:** Bellek bant genişliğini ikiye katlar, özellikle APU sistemlerde kritik performans artışı sağlar.

## 1.4. Güç Kaynağı (PSU)
* **80+ Sertifikası:** Enerji verimliliğini gösterir (White, Bronze, Silver, Gold, Platinum, Titanium).
* **Capacitors:** Japon kapasitörler, uzun ömürlülük ve düşük gürültü (ripple) için tercih edilir.

---
[README'ye Dön](../README.md)
