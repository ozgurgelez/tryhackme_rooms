# Bir isteğin izini kayıtlarda sürmek

Kullanıcı ekranda bir hata gördüğünde, hangi bileşenin hatayı ürettiğini anlamak için farklı kaynakları karşılaştırırım.

| Kayıt kaynağı | Aradığım bilgi |
| --- | --- |
| Ters vekil sunucu (reverse proxy) | İstek ne zaman geldi ve hangi durum koduyla yanıtlandı? |
| Uygulama | Hangi işlem çalıştı ve nasıl sonuçlandı? |
| Veritabanı | Aynı zaman aralığında bekleme veya bağlantı sorunu yaşandı mı? |

Ortak bir istek kimliği (request ID), aynı saniyede gelen çok sayıda işlemi birbirinden ayırmaya yardımcı olur. Oturum çerezlerini kayıtlara yazmadan da bu ilişki kurulabilir.

[Konu notlarına dön](../README.md)
