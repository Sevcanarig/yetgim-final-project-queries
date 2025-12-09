🏆 YetGim Final Project – Database Management System

Bu proje, YetGim eğitim programı kapsamında geliştirilmiş kapsamlı bir veritabanı yönetim sistemi projesidir.
Spor kulüpleri, oyuncular, koçlar, ligler, sponsorluklar ve branşlar gibi birçok yapıyı içeren ilişkisel bir veri modeli tasarlanmış ve SQL ile uygulaması gerçekleştirilmiştir.

📌 Proje İçeriği

Projede aşağıdaki yapı ve işlemler yer almaktadır:

🔹 Veritabanı Modeli

Takımlar, oyuncular, koçlar, ligler, sponsorluklar, branşlar ve ülkeler için tablolar

One-to-many ve many-to-many ilişkiler

Ara tablo kullanımları (team_leagues, teams_branches, players_positions vb.)

Diyagram: DrawSQL üzerinde hazırlanmış şema

🔹 SQL Uygulamaları

Tüm tablo oluşturma komutları (DDL)

Veri ekleme, güncelleme ve silme işlemleri (DML)

İlişkisel sorgular (JOIN, GROUP BY, HAVING, subquery)

Fonksiyonlar (FUNCTION)

Trigger yapıları

Gelişmiş analiz sorguları

🔹 İş Mantığı & Veri Bütünlüğü

Fonksiyonlar ve triggerlar, sistemdeki işlemlerin otomatik yönetilmesini ve veri bütünlüğünün korunmasını sağlar.
Örnek olarak:

Belirli durum değişikliklerinde otomatik veri güncelleme

Pozisyon, takım, lig ve sponsorluk ilişkilerinin kontrolü

İş kurallarının veritabanı seviyesinde uygulanması
