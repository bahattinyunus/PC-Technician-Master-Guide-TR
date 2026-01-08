# 💻 4. İşletim Sistemi ve Yazılım Yönetimi

Donanım ne kadar güçlü olursa olsun, yazılım kötü yönetilirse sistem verimsizleşir.

## 4.1. UEFI vs Legacy / GPT vs MBR
Modern sistemlerde mutlaka **UEFI** ve **GPT** yapısı kullanılmalıdır.
* **UEFI:** Daha hızlı açılış, Secure Boot desteği ve modern arayüz.
* **GPT:** 2TB üzeri disk desteği ve daha fazla bölümlendirme imkanı.

## 4.2. Sürücü (Driver) Stratejisi
* **Altın Kural:** Driver Booster gibi üçüncü taraf otomatik yükleyicilerden **uzak durun**.
* **Donanım Kimliği (Hardware ID):** Bilinmeyen aygıtları `Aygıt Yöneticisi -> Özellikler -> Ayrıntılar -> Donanım Kimlikleri` yolundan kopyalayarak üreticinin sitesinden bulun.
* **Chipset Driver:** Windows Update'e güvenmeyin, mutlaka anakart üreticisinin sitesinden chipset sürücüsünü manuel kurun.

## 4.3. Kayıt Defteri (Registry) ve Servisler
* **Debloat:** Windows ile gelen gereksiz uygulamaların (`Bloatware`) PowerShell scriptleri ile temizlenmesi.
* **Telemetry:** Windows'un veri toplama özelliklerinin kapatılması işlemci yükünü azaltır.

---
[README'ye Dön](../README.md)
