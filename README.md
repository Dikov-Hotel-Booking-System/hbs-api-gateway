# 🚀 Hbs-api-gateway

> Внешняя точка входа в Hotel Booking System

---

## 📌 Описание

API Gateway направляет внешние запросы к сервисам Hotel Booking System.

---

## 📘 Документация по процессам

- ### [GitHub Flow](docs/github_flow.md)

---

## 🛠️ Стек технологий

- ☕ Java 21 (язык разработки)
- 🌱 Spring Boot 4.1.2 (основа приложения)
- 🚪 Spring Cloud Gateway Server WebFlux (основа API Gateway)
- 🔎 Spring Cloud 2025.1.4 и Eureka Discovery Client (регистрация сервисов)
- 🐘 Gradle 9.5.1 с Kotlin DSL (сборка)
- 🐳 Docker и GitHub Actions (сборка образа и CI)

---

## 🚀 Локальный запуск

1. Установить JDK 21 и запустить [Eureka](https://github.com/Dikov-Hotel-Booking-System/hbs-eureka-server).
2. Из корня проекта выполнить команду.

   ```powershell
   .\gradlew.bat bootRun
   ```

---

## 🔗 Полезные ссылки

| Ссылка | Примечание |
|--------|------------|
| [Репозиторий](https://github.com/Dikov-Hotel-Booking-System/hbs-api-gateway) | Исходный код сервиса |
| [GitHub Actions](https://github.com/Dikov-Hotel-Booking-System/hbs-api-gateway/actions) | Запуски CI |
