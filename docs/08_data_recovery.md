# 💾 8. Veri Kurtarma (Data Recovery)

Veri kaybı yaşayan bir müşteri için teknisyen, "son umut" kapısıdır.

## 8.1. Hata Tipleri: Mantıksal vs Fiziksel
* **Mantıksal (Logical):** Disk çalışıyor ancak veriler silinmiş, formatlanmış veya RAW formatına düşmüş.
* **Fiziksel (Physical):** Disk kafa vuruyor (clicking), motor dönmüyor veya elektronik kart (PCB) yanmış.
  * *NOT:* Fiziksel arızalarda diski açmak "tozsuz oda" (cleanroom) gerektirir. Profesyonel laboratuvara yönlendirin.

## 8.2. Kurtarma Yazılımları
1. **R-Studio:** Sektör standardı, çok güçlü tarama algoritması.
2. **TestDisk:** Bozulan partition tablolarını tamir etmek için mükemmeldir.
3. **PhotoRec:** Dosya formatına göre dosya kurtarma yapar (metadata bozulsa bile).
4. **Recuva:** Basit, kullanıcı dostu başlangıç seviyesi araç.

## 8.3. Veri Güvenliği ve İmaj Alma
Arızalı disk üzerinde doğrudan çalışmayın!
* **Disk Cloning:** Mümkünse diskin tam bir imajını (`.dd` veya `.img`) başka bir diske alın ve kurtarmayı bu imaj üzerinden yapın.
* **Trim Sorunu:** SSD'lerde silinen veriyi kurtarmak, `TRIM` komutu nedeniyle HDD'lere göre çok daha zordur.

---
[README'ye Dön](../README.md)
