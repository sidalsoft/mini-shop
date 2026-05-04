# 🛒 Mini Shop (Fullstack E-commerce, .NET)

Тестовое задание: полноценное fullstack приложение интернет-магазина.
Проект демонстрирует разработку **Backend (.NET) + Frontend (React) + DevOps (Docker)**.

---

# 🚀 Быстрый старт (1 команда)

```bash
docker-compose up --build
```

---

## 🌐 После запуска

* Frontend: http://localhost:3000
* Backend API: http://localhost:8080
* Swagger: http://localhost:8080/swagger

---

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

Frontend: https://github.com/sidalsoft/mini-shop-frontend#net  
Backend (.NET): https://github.com/sidalsoft/mini-shop-backend-net

---

# 🧱 Архитектура

```text
Frontend (React)
        ↓
REST API (.NET Web API)
        ↓
Application Layer
        ↓
Infrastructure Layer (EF Core)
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

# 🧰 Технологии

## Backend

- .NET 8
- ASP.NET Core
- EF Core
- PostgreSQL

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

# 👨‍💻 Автор

**Saidali S.**
Senior Java / .NET Backend Developer

---

# ⭐ Примечание

Проект реализован с упором на:

* читаемость кода
* масштабируемость
* удобство запуска

👉 Достаточно одной команды для полного запуска системы
