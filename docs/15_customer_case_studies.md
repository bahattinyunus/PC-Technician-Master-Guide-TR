# 🏥 15. Teknik Servis Vaka Analizleri (Case Studies)

Gerçek hayattan senaryolar üzerinden pratik çözüm yolları.

## Vaka 1: "Sistem çalışıyor ama görüntü yok"
* **Senaryo:** Fanlar dönüyor, RGB'ler yanıyor ancak ekrana görüntü gelmiyor.
* **Adımlar:**
  1. Monitör kablosunun ekran kartına takılı olduğunu doğrula.
  2. Statik elektrik boşaltımı yap (Gücü çek, açma tuşuna 10 saniye basılı tut).
  3. RAM'leri tek tek dene ve yuvaları temizle.
  4. BIOS pilini çıkararak CMOS sıfırla.

## Vaka 2: "Rastgele donmalar ve kapanmalar"
* **Senaryo:** Bilgisayar bazen 2 saat bazen 5 dakika sonra donuyor.
* **Adımlar:**
  1. Isı değerlerini (HWMonitor) kontrol et; 90°C üzeri risklidir.
  2. PSU (Güç kaynağı) voltaj kanallarını test et/değiştir.
  3. Disk sağlığını (HD Tune) kontrol et; bad sector var mı?
  4. RAM'ler için `MemTest86` testi çalıştır.

---
[README'ye Dön](../README.md)
