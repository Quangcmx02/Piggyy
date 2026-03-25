## Frontend 
Core: ReactJS, TypeScript.

Build Tool: Vite 

UI Framework: Material UI  + Emotion

## Backend
Core: Java 21, Spring Boot 3.x.

Architecture: Spring Cloud (API Gateway, Consul Service Discovery).

Resilience: Resilience4j (Circuit Breaker) .

Database: MySQL

Message Broker: RabbitMQ .

Scheduling: Spring Scheduled .


## Architecture
api-gateway (Port 8080): Nận request từ Client, xử lý CORS, xác thực JWT và định tuyến bằng Consul tích hợp Circuit Breaker.

identity-service (Port 8081): Quản lý User,xác thực JWT, gửi sự kiện đăng ký qua MQ.

transaction-service (Port 8082):  (Ví, Giao dịch, Danh mục, Scheduler Định kỳ, Báo cáo).

notification-service (Port 8083):  RabbitMQ  thực hiện gửi Email .


## APi chính 
Auth: POST /api/auth/login, POST /api/auth/register

User: GET /api/users/me

Wallets: GET /api/wallets, POST /api/wallets, DELETE /api/wallets/{id}

Transactions: GET /api/transactions , POST /api/transactions .

Categories: GET /api/categories, POST /api/categories

Recurring: GET /api/recurring-transactions, POST /api/recurring-transactions

Reports: GET /api/reports/monthly-summary, GET /api/reports/category-breakdown


## Demo
https://github.com/user-attachments/assets/1525826c-89b5-4910-982a-12f12e0a99ab


https://github.com/user-attachments/assets/07706bec-8518-4749-bfdb-14f4c51806a0





