# 🔧 7. İleri Seviye Onarım Teknikleri

Bazı arızalar sadece parça değişimiyle değil, ince işçilik ve özel ekipmanla çözülür.

## 7.1. Laptop Gövde ve Menteşe Onarımı
Laptop menteşelerinin sertleşmesi, kasa plastiklerinin kırılmasına neden olur.
* **Menteşe Gevşetme:** Menteşe somununun 1/4 tur gevşetilmesi kapağın daha rahat açılmasını sağlar.
* **Plastik Kaynağı & Epoksi:** Kırılan yuvaların (screw posts) epoksi reçine veya sanayi tipi yapıştırıcılar ile güçlendirilerek yeniden oluşturulması.

## 7.2. Ekran Değişimi ve Panel Tipleri
* **EDP Pin Sayısı:** 30 pin vs 40 pin farkı.
* **Yenileme Hızı (Hz):** 60Hz panel yerine 144Hz takarken kablonun (LVDS/eDP) bant genişliği desteği kontrol edilmelidir.
* **Parlak vs Mat:** Kullanım amacına göre panel seçimi.

## 7.3. BIOS Flashing (EEPROM Programmer)
Yazılımsal olarak çökmüş, açılmayan veya şifrelenmiş cihazlar için:
* **CH341A Programmer:** BIOS çipini doğrudan okuyan ve yazan ekonomik araç.
* **Mandallı Okuma (SOP8 Clip):** Çipi lehimden sökmeden okuma denemesi (her zaman stabil çalışmaz).
* **Clear ME Region:** Intel sistemlerde sadece BIOS yazmak yetmez; Management Engine bölgesinin temizlenmesi gerekebilir.

---
[README'ye Dön](../README.md)
