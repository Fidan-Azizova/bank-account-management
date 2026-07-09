# 🏦 Bank Account Management System API

Bu layihə **Java 17** və **Spring Boot 3** istifadə edilərək yaradılmış sadə bir Bank Hesablarının İdarəedilməsi REST API layihəsidir.

## 🚀 Özəlliklər
- Yeni bank hesabının yaradılması
- Hesab nömrəsinə görə balansın yoxlanılması
- Hesaba mədaxil (Deposit) edilməsi
- Hesabdan məxaric (Withdraw) edilməsi (balans yoxlanışı ilə)

## 🛠️ Texnologiyalar
- Java 17
- Spring Boot 3.x
- Spring Data JPA
- H2 In-Memory Database (Yaddaş daxili test bazası)

## 📌 API Endpoint-ləri
- `POST /api/accounts` - Hesab yaratmaq
- `GET /api/accounts/{accountNumber}` - Hesab məlumatlarını gətirmək
- `POST /api/accounts/{accountNumber}/deposit` - Balansı artırmaq (`{"amount": 500}`)
- `POST /api/accounts/{accountNumber}/withdraw` - Balansdan pul çıxarmaq (`{"amount": 200}`)
