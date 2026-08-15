<div align="center">

# 🇹🇷 Unitree Hünerli El Rehberi — Dex5-1, Dex3-1, Dex1-1

**Unitree Robotics Türkiye Resmi Distribütörü · [Robotlar.org](https://www.robotlar.org)**

👉 **Tam Türkçe rehber: [robotlar.org/tr/rehber/unitree-dex5-1-hunerli-el](https://www.robotlar.org/tr/rehber/unitree-dex5-1-hunerli-el)**

</div>

---

## 🤖 Bu Depo Nedir?

Unitree'nin insansı ekosistemi için üç farklı uç işlevci var: beş parmaklı **Dex5-1**, üç parmaklı **Dex3-1** ve iki parmaklı tutucu **Dex1-1**. Bu depo üçünün teknik farklarını ve hangi görevde hangisinin seçileceğini Türkçe özetler.

Kural basit: görev **kutu/nesne taşıma, ayrıştırma ve tekrarlı endüstriyel kavrama** ise Dex1-1 tutucu daha dayanıklı ve ekonomiktir. Görev **insan benzeri beceri, alet kullanımı veya manipülasyon araştırması** ise Dex5-1 doğru donanımdır.

## ✋ Dex5-1 — Teknik Özet

| Değer | Dex5-1 |
|---|---|
| Serbestlik derecesi | **20** (16 aktif + 4 bağlı) |
| Eklem dağılımı | Başparmak 4, diğer dört parmakta 3'er aktif |
| Boyut | 217,3 × 127,5 × 72,1 mm |
| Ağırlık | 1.100 g |
| Min. kavrama çapı | 10 mm |
| Parmak ucu tekrarlanabilirliği | ±1 mm |
| Parmak ucu kuvveti | 10 N |
| Dört parmak yan salınımı | ±22° |
| Kontrol döngüsü | **1000 Hz** |

Başparmak eklem aralıkları: −33,5°…39° / 0-100° / 0-110° / 0-92°. Dört parmakta 0-90° / 0-95°, bağlı uç eklem 0-81°.

Beş parmağın her biri **bağımsız olarak değiştirilebilir** — sahada arızalanan parmak tüm eli servise göndermeden yenilenir.

## 🔑 Asıl Fark: Geri Sürülebilir Eklemler

Üreticinin öne çıkardığı tasarım kararı, tüm parmak eklemlerinin **akıcı ters yönlü sürüşü (backdrivability)** desteklemesi: ele dışarıdan kuvvet uygulandığında eklemler direnmeden hareket eder.

Bu, "katı el" problemini ortadan kaldırır. Nesneyle temas yumuşar, kavrama akıcılaşır ve en önemlisi **pekiştirmeli öğrenme politikaları** gerçek donanımda güvenle çalıştırılabilir.

## 🖐 Dokunsal Sürüm: Dex5-1P

Standart Dex5-1 ile dokunsal algılı **Dex5-1P** aynı mekaniği paylaşır; fark algıdadır.

- Tek elde **12 dizide 94 basınç sensörü**
- Avuç içinde 2×5; beş parmak ucu ve beş parmak yastığının her birinde 2×3; dört parmak kökünde 2×3
- Algı aralığı **10 g – 2.500 g**
- Sensörler **20 kg**'a kadar kuvvete hasarsız dayanır

## 🎛 Kontrol Mimarisi

Komut seti eklem modu, konum, hız, tork, **sertlik ve sönümleme** katsayılarını kapsar. Geri besleme zengindir: eklem konum/hız/tork/sıcaklık, gerilim-akım ve IMU verisi. P sürümünde buna sensör basınç ve sıcaklık değerleri eklenir.

Üreticinin dikkat çeken notu: **12 özgün mikro kuvvet kontrollü kompozit eklem** kullanılıyor.

## 🎯 Kimin İçin

Geri sürülebilirlik + dokunsal dizi + 1000 Hz kontrol, öğrenme tabanlı manipülasyonun **üç donanım ön koşuludur**. Dex5-1 bu üçünü tek pakette toplar.

Yürürken hünerli manipülasyon ve UnifoLM-WMA gibi çalışmaların hedeflediği görev sınıfının el donanımı tam olarak budur. İnsansı platform tarafında **G1** ve **H2** projelerinde el konfigürasyonu olarak kullanılır.

## 📊 Hangi El, Hangi Görev

| Görev | Uygun el | Neden |
|---|---|---|
| Kutu/nesne taşıma, ayrıştırma | **Dex1-1** | Dayanıklı, ekonomik, tekrarlı işte yeterli |
| Endüstriyel kavrama hattı | **Dex1-1** | Bakım maliyeti düşük |
| Alet kullanımı, insan benzeri beceri | **Dex5-1** | 20 DoF, ±1 mm tekrarlanabilirlik |
| Manipülasyon araştırması, RL | **Dex5-1** | Geri sürülebilir eklem, 1000 Hz |
| Dokunsal geri besleme çalışmaları | **Dex5-1P** | 94 sensör, 10 g hassasiyet |

## 🇹🇷 Türkiye'de Tedarik

Her üç el de bağımsız ya da insansı konfigürasyonuyla birlikte tedarik edilebilir. Robotlar.org, Unitree Türkiye yetkili distribütörü olarak kurulum, SDK yapılandırması ve laboratuvar devreye alma desteği verir.

- **[Unitree G1 — fiyat ve teknik veriler →](https://www.robotlar.org/tr/insansi-robotlar/unitree-g1)**
- [Unitree H2 →](https://www.robotlar.org/tr/insansi-robotlar/unitree-h2)
- [Dex1-1 robotik tutucu →](https://www.robotlar.org/tr/rehber/unitree-dex1-1-robotik-tutucu)
- [Dex3-1 hünerli el →](https://www.robotlar.org/tr/rehber/unitree-dex3-1-hunerli-el)

## 📚 Türkçe Rehberler

- [Unitree SDK2 kurulum ve geliştirici rehberi →](https://www.robotlar.org/unitree/sdk-rehberi)
- [G1 ile yürürken hünerli manipülasyon (CoorDex) →](https://www.robotlar.org/tr/rehber/unitree-g1-yururken-hunerli-manipulasyon)
- [Tüm Unitree açık kaynak rehberleri →](https://www.robotlar.org/tr/acik-kaynak)

## 🔗 İlgili Unitree Türkçe Depoları

[SDK2](https://github.com/Unitree-Turkiye/unitree-sdk2-turkce) ·
[ROS2](https://github.com/Unitree-Turkiye/unitree-ros2-turkce) ·
[RL Gym](https://github.com/Unitree-Turkiye/unitree-rl-gym-turkce) ·
[MuJoCo](https://github.com/Unitree-Turkiye/unitree-mujoco-turkce) ·
[Teleoperasyon](https://github.com/Unitree-Turkiye/unitree-teleoperasyon-turkce) ·
[G1](https://github.com/Unitree-Turkiye/unitree-g1-turkce) ·
[🏠 Unitree Türkiye](https://github.com/Unitree-Turkiye)

---

> ℹ️ **Unitree Türkiye** — Unitree Robotics'in Türkiye resmi satış ve teknik distribütörü. Robot tedariki, kurulum, eğitim ve Türkçe SDK desteği: **[robotlar.org](https://www.robotlar.org/tr/unitree)** · 📧 info@robotlar.org

© 2026 **www.robotlar.org**
