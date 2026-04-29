# 🛒 Mini Shop (Fullstack E-commerce)

Тестовое задание: полноценное fullstack приложение интернет-магазина.
Проект демонстрирует разработку backend + frontend + DevOps (Docker).

---

# 🚀 Быстрый старт (1 команда)

```bash
docker-compose up --build
```

---

## 🌐 После запуска

* Frontend: http://localhost:3000
* Backend API: http://localhost:8080
* Swagger: http://localhost:8080/swagger-ui.html

## 🔐 Данные администратора

При первом запуске автоматически создаётся пользователь с ролью **ADMIN**:

```text
Email: admin@gmail.com
Password: admin
```

> ⚠️ Админ создаётся автоматически, если пользователь с таким email отсутствует в базе данных.
---

# 🔥 Особенность проекта

> ❗ Проект запускается **без предварительного клонирования**
> Docker автоматически скачивает репозитории и поднимает все сервисы

```text
docker-compose → clone → build → run 🚀
```

## 🌐 Repositories

* Frontend: https://github.com/sidalsoft/mini-shop-frontend
* Backend: https://github.com/sidalsoft/mini-shop-backend
  
---

# 🧱 Архитектура

```text
Frontend (React)
        ↓
REST API (Spring Boot)
        ↓
Service Layer
        ↓
Repository (JPA)
        ↓
PostgreSQL
```

---

# 📦 Возможности

## 👤 Аутентификация

* JWT авторизация
* Роли (USER / ADMIN)
* Защита API

---

## 🛍️ Товары

* Просмотр списка товаров
* Фильтрация (название, категория, цена)
* Дата создания
* Бейдж "Новинка"

---

## 🛒 Корзина

* Добавление / удаление товаров
* Изменение количества
* Пересчёт суммы
* Optimistic UI

---

## 📦 Заказы

* Оформление заказа:

    * имя
    * телефон (валидация)
    * адрес
* История заказов
* Статусы
* Дата создания

---

## ⚙️ Админ-панель

* CRUD товаров
* CRUD категорий
* Soft delete

---

## 🌍 i18n

* Русский / English
* Перевод UI и ошибок

---

# 🔐 Безопасность

* Spring Security
* JWT
* RBAC (Role-Based Access Control)

---

# 🧰 Технологии

## Backend

* Java 17
* Spring Boot
* Spring Security
* JPA / Hibernate
* PostgreSQL
* Liquibase

## Frontend

* React + TypeScript
* Redux Toolkit
* TailwindCSS
* Axios
* i18next

## DevOps

* Docker
* Docker Compose
* Multi-stage build
* ENV конфигурация

---

# 💎 Особенности реализации

* Clean architecture (Controller → Service → Repository)
* Soft delete
* Global exception handler
* DTO separation
* Optimistic UI
* i18n (frontend + backend)
* ENV конфигурация (без хардкода)

---

# 👨‍💻 Автор

**Saidali S.**
Senior Java Backend Developer

---

# ⭐ Примечание

Проект реализован с упором на:

* читаемость кода
* масштабируемость
* удобство запуска

👉 Достаточно одной команды для полного запуска системы
