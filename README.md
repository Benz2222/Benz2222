# Hi, I'm Dung 👋

**Backend Developer (Fresher)** · Software Engineering student at FPT University · Binh Duong, Vietnam

I build secure, well-tested backend services with **C# / ASP.NET Core** and **PostgreSQL**, and I'm also learning **Java / Spring Boot**.
I care about clean architecture, authentication and security, automated testing, and shipping with Docker and CI/CD.

- 🔭 Currently building **DigitalVault**, a digital-legacy platform (ASP.NET Core · EF Core · PostgreSQL · SignalR)
- 🌱 Learning: system design, microservices, Spring Boot
- 💼 Open to **Fresher / Junior Backend Developer** roles
- 📫 [tridung2202.work@gmail.com](mailto:tridung2202.work@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dung-nguyen-23b724437/)

## 🛠 Tech stack

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 📌 Featured projects

### [DigitalVault](https://github.com/Benz2222/DigitalVault_Backend) — Digital legacy management platform
Owners store digital assets securely, allocate them to beneficiaries, and hand them over after death through an Executor → Legal Verifier workflow.
- ASP.NET Core (.NET 10) REST API, 3-layer architecture, 130+ endpoints
- JWT + rotating refresh tokens, Google sign-in, 2FA (TOTP / email OTP), RBAC with resource-scoped queries
- Envelope encryption for secrets, rate limiting, optimistic concurrency, SignalR real-time chat
- 600+ unit & integration tests (xUnit, Testcontainers) · GitHub Actions CI/CD → Docker (GHCR) → Render

`C#` `ASP.NET Core` `EF Core` `PostgreSQL` `SignalR` `Docker` `GitHub Actions`

### [FinPilot](https://github.com/Benz2222/FinPilot) — Cash-flow forecasting for online shops *(in development, backend developer)*
Forecasts a shop's daily cash balance up to 56 days ahead so owners know whether buying stock today leaves enough money for salaries, rent and suppliers.
- ASP.NET Core (.NET 10) API with a separate forecasting engine and what-if scenarios
- ASP.NET Core Identity cookie auth, CSRF protection, per-shop data isolation, audit log
- CSV/XLSX import with preview, validation, atomic batch commit and SHA-256 duplicate detection

`C#` `ASP.NET Core` `EF Core` `PostgreSQL` `Docker` `Render`

### [PizzaApp](https://github.com/Benz2222/PizzaApp) — Pizza ordering system (microservices learning project)
Six .NET 8 microservices (Auth, Category, Product, Cart, Order, Payment) behind a YARP API Gateway, with a Flutter mobile app and PayOS QR payment.
- Database per service (MongoDB), RabbitMQ events (`OrderCreated`, `PaymentSucceeded`)
- Payment behind an `IPaymentGateway` abstraction: switch between mock and PayOS with one environment variable

`C#` `.NET 8` `YARP` `MongoDB` `RabbitMQ` `Docker` `Flutter`
