# 🧬 14. BIOS ve UEFI Uzmanlık Rehberi

Modern sistemlerin en temel yazılımı olan BIOS/UEFI, sistemin "ruhuna" erişim sağlar.

## 14.1. Güvenlik ve Önyükleme
* **Secure Boot:** Sadece güvenilir (imzalı) yazılımların başlamasına izin verir. Linux veya eski sistemler yüklerken kapatılması gerekebilir.
* **TPM 2.0:** Windows 11 için zorunlu olan güvenlik modülüdür. Anakart BIOS'undan (fTPM/PTT) aktif edilmelidir.

## 14.2. Gelişmiş Ayarlar
* **Fast Boot:** Post aşamasını kısaltır ancak BIOS'a giriş tuşunun algılanmasını zorlaştırabilir.
* **CSM (Compatibility Support Module):** Eski (Legacy) işletim sistemlerini modern UEFI donanımlarda çalıştırmak için kullanılır.
* **Overclocking Profileri:** XMP, DOCP veya EXPO profilleriyle RAM hızlarını optimize etme.

---
[README'ye Dön](../README.md)
