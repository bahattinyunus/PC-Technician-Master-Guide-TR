# 🗄️ 12. Sunucu Sistemleri ve RAID Yapıları

Kurumsal düzeyde veri güvenliği ve sürekliliği için sunucu mimarilerini anlamak şarttır.

## 12.1. RAID (Redundant Array of Independent Disks) Seviyeleri
RAID, birden fazla diski birleştirerek performans veya veri güvenliği sağlar.
* **RAID 0 (Stripping):** Veriyi disklere böler. Hız tavan yapar ama bir disk bozulursa her şey gider.
* **RAID 1 (Mirroring):** Verinin aynısını diğer diske yazar. %100 yedeklilik sağlar.
* **RAID 5 (Parity):** En az 3 disk gerektirir. Bir disk bozulsa bile sistem çalışmaya devam eder; veri güvenliği ve performans dengelidir.
* **RAID 10:** RAID 1 ve RAID 0'ın birleşimidir. Hem hız hem de maksimum güvenlik sağlar.

## 12.2. Sunucu Donanımları
* **ECC RAM (Error Correction Code):** Bellek hatalarını anında tespit edip düzelten, sunucu kararlılığı için kritik bellek türü.
* **Hot-Swap:** Sistemi kapatmadan disk veya güç kaynağı değiştirebilme özelliği.
* **IPMI / iDRAC / ILO:** Bilgisayar kapalı olsa bile uzaktan yönetim ve izleme sağlayan donanımsal yönetim birimleri.

---
[README'ye Dön](../README.md)
