# Merhaba, ben Kaan 👋

Bilgisayar mühendisliği öğrencisiyim. **Gömülü sistemler, yapay zeka ve oyun geliştirme** alanlarında proje yaparak öğreniyorum. Şu an en çok robotik yazılım tarafında, yani donanım ile yapay zekanın buluştuğu yerde çalışıyorum.

*Computer engineering student learning by building: embedded systems, AI, game dev.*

---

## 🤖 Öne çıkan projeler

### [Pet Robot: Kutu Kafalı Kedi](https://github.com/KageRon7/pet-robot)
Masada duran ve kullanıcının yüz ifadesine göre tepki veren kedi robot. **8 kişilik ekip projesi.**

**Benim sorumluluğum:** Router ve donanım soyutlama katmanı (HAL)
- `asyncio` tabanlı mesaj yönlendirici: görüntü işleme → beyin (kural tabanlı / LLM) → hareket
- **ESP32 ile seri protokol:** JSON komutlar, `seq/ack`, 1 sn'lik ping, bağlantı koparsa nötr pozisyona dönme
- **HAL:** Aynı kod hem ekrandaki simülatörü hem gerçek robotu (5 servo) sürüyor
- 25 Hz keyframe animasyon oynatma ve interpolasyon, kafa takibi, refleks tablosu
- Beyin hata verirse ya da 5 sn içinde cevap gelmezse sistem durmuyor, güvenli moda geçiyor
- Avatar uygulamasıyla UDP bağlantısı ve her parça için `pytest` testleri

`Python` `asyncio` `pyserial` `Pydantic` `ESP32` `MediaPipe` `pytest`

### [Saywright](https://github.com/Kaan-45/saywright)
Türkçe sohbet ederek alışveriş sitesi kurduran yapay zeka destekli site oluşturucu. Claude API'nin çıktısı Zod şemasıyla sınırlanıyor, yani model kod yazmıyor, sadece doğrulanmış ayar dolduruyor. **[Canlı demo](https://saywright.vercel.app)**

`TypeScript` `Next.js` `Claude API` `Postgres`

---

## 🧭 Şu an üzerinde çalıştıklarım
- [ ] Pet Robot: gerçek donanıma geçiş
- [ ] Her ilgi alanında küçük bir proje *(yakında)*

## 🛠️ Kullandığım araçlar
**Diller:** Python · C++ · C# · TypeScript  
**Donanım:** ESP32 · Servo motorlar · Wokwi simülatörü  
**Diğer:** Git/GitHub (PR akışı) · pytest · OpenCV/MediaPipe · Claude API

## 📫 İletişim
[LinkedIn](https://www.linkedin.com/in/kaan-mirac-akba%C5%9F-24b352355/)
