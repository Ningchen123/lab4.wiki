# API Документация

## Базовый URL

https://api.ecommerce.com/v1


## Основные endpoints

### Аутентификация

POST /auth/login
POST /auth/register


### Товары

GET /products
GET /products/{id}
POST /products
PUT /products/{id}
DELETE /products/{id}


### Заказы

GET /orders
POST /orders
GET /orders/{id}
PUT /orders/{id}


### Пользователи

GET /users
PUT /users/{id}


## Пример запроса

// Получение списка товаров
fetch('/api/products')
.then(response => response.json())
.then(data => console.log(data));


## Коды ответов
- 200: Успешно
- 201: Создано
- 400: Ошибка запроса
- 401: Не авторизован
- 404: Не найдено
- 500: Ошибка сервера