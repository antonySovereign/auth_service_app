REST API сервис на Go для регистрации и аутентификации пользователей с безопасным хранением паролей с использованием bcrypt.

Проект демонстрирует построение backend-аутентификации, работу с базой данных PostgreSQL и применение best practices безопасности.

---

## 🚀 Возможности

* Регистрация пользователей
* Аутентификация (логин)
* Хэширование паролей с bcrypt
* Валидация входных данных
* Обработка ошибок и корректные HTTP-ответы
* Работа с PostgreSQL через ORM (GORM)

---

## 🧱 Технологии

* Go
* PostgreSQL
* GORM
* Chi Router
* bcrypt

---

## 📁 Структура проекта

```id="u7v2p1"
auth_service_api/
├── cmd/api/main.go
├── internal/
│   ├── core/          # доменные модели
│   ├── http/          # HTTP слой (handlers)
│   ├── repo/          # работа с БД
│   └── platform/      # конфигурация
├── go.mod
└── README.md
```

---

## ⚙️ Настройка

### 1. Создание базы данных

```sql id="1u6r9m"
CREATE DATABASE auth_service;
```

---

### 2. Переменные окружения

Создай `.env` файл:

```env id="xk9e0c"
DB_DSN=postgres://postgres:password@localhost:5432/auth_service?sslmode=disable
BCRYPT_COST=12
APP_ADDR=:8080
```

---

## ▶️ Запуск проекта

```bash id="n8t3lw"
git clone https://github.com/antonysovereign/auth_service_api
cd auth_service_api

go mod tidy
go run cmd/api/main.go
```

Сервер:
http://localhost:8080

---

## 📡 API

### Регистрация

```http id="0cl2rs"
POST /auth/register
```

```json id="2tb2j9"
{
  "email": "user@example.com",
  "password": "Secret123!"
}
```

---

### Логин

```http id="g3v6ek"
POST /auth/login
```

---

## 🧪 Примеры

```bash id="f4r8tu"
# Регистрация
curl -X POST http://localhost:8080/auth/register \
-H "Content-Type: application/json" \
-d '{"email":"user@example.com","password":"Secret123!"}'

# Логин
curl -X POST http://localhost:8080/auth/login \
-H "Content-Type: application/json" \
-d '{"email":"user@example.com","password":"Secret123!"}'
```

---

## 🧠 Модель данных

```go id="y9f2mc"
type User struct {
    ID           int64
    Email        string
    PasswordHash string
    CreatedAt    time.Time
    UpdatedAt    time.Time
}
```

---

## 🔐 Безопасность

* Пароли хэшируются с использованием bcrypt
* Используется cost factor (по умолчанию 12)
* Хэши не могут быть расшифрованы
* Универсальные ошибки для предотвращения утечек

---

## ⚡ Особенности

* Чистое разделение слоёв (HTTP / Repo / Core)
* Использование ORM (GORM)
* Простая расширяемая архитектура
* Подходит как база для auth-сервиса
