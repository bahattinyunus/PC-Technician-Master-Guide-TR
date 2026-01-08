# ⚡ 9. Performans Optimizasyonu ve Tuning

Sistemi sadece çalıştırmak yetmez; onu sınırlarına kadar verimli hale getirmek gerekir.

## 9.1. Undervolting (Voltaj Düşürme)
İşlemciye giden voltajı, performanstan ödün vermeden düşürerek sıcaklığı azaltma işlemidir.
* **ThrottleStop / Intel XTU:** Intel işlemciler için voltaj kontrolü.
* **AMD PBO (Precision Boost Overdrive) & Curve Optimizer:** Ryzen işlemcilerde her çekirdek için voltaj eğrisi belirleme.
* *Sonuç:* Daha az ısı, daha yüksek "boost" süreleri ve daha sessiz fanlar.

## 9.2. RAM Overclock ve Timing (Zamanlama)
* **XMP/EXPO:** Hazır profillerin ötesine geçerek `CL` (Latency) değerlerini düşürmek.
* **FCLK (Infinity Fabric):** Ryzen sistemlerde bellek hızı ile işlemci iç veri yolu hızını senkronize etmek (genellikle 1:1 oranında).

## 9.3. Grafik Birimi (GPU) Tuning
* **MSI Afterburner:** Voltaj eğrisi (Voltage Curve) düzenleyerek ekran kartını hem daha serin hem daha performanslı çalıştırma.
* **Viper/Fan Curve:** Fanların hangi sıcaklıkta ne hızda döneceğini manuel belirleme.

---
[README'ye Dön](../README.md)
