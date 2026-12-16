# Автотесты API в Postman - Restful Booker & DummyJSON QA Suite

🌐 [Read in English](README.md)

Коллекции сквозных, контрактных и параметризованных (Data-Driven) API-проверок, практический справочник и workflow автоматического запуска для учебных стендов **Restful Booker** и **DummyJSON**: цепочка CRUD-запросов с динамической передачей переменных окружения, валидация JSON Schema (`tv4`), Data-Driven прогоны с внешним файлом данных, автопроверки на JavaScript (`pm.test`), очистка тестовых данных после прогона, запуск из консоли через Newman и автозапуск в GitHub Actions.

## Структура репозитория

| Путь (RU) | Путь (EN) | Описание |
| :--- | :--- | :--- |
| [`.github/workflows/newman.yml`](.github/workflows/newman.yml) | [`.github/workflows/newman.yml`](.github/workflows/newman.yml) | Workflow GitHub Actions для запуска обеих коллекций через Newman при `push` / `pull_request` в `main` или вручную (`workflow_dispatch`) |
| [`postman_cheat_sheet.ru.md`](postman_cheat_sheet.ru.md) | [`postman_cheat_sheet.md`](postman_cheat_sheet.md) | Шпаргалка для QA: области видимости переменных, типовые проверки `pm.test`, валидация JSON, отладка ошибок `401`/`403` и команды Newman |
| [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json) | [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json) | Коллекция Postman v2.1 с 6 последовательными CRUD/Auth запросами для **Restful Booker** и автопроверками `pm.test` |
| [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | Файл окружения (`base_url`, учетные данные и переменные `token` / `booking_id`) |
| [`collections/dummyjson-contract-ddt.postman_collection.json`](collections/dummyjson-contract-ddt.postman_collection.json) | [`collections/dummyjson-contract-ddt.postman_collection.json`](collections/dummyjson-contract-ddt.postman_collection.json) | Коллекция для **DummyJSON**: контрактная валидация JSON Schema (`tv4`) и Data-Driven тесты авторизации |
| [`data/dummyjson-login-data.json`](data/dummyjson-login-data.json) | [`data/dummyjson-login-data.json`](data/dummyjson-login-data.json) | Внешний файл тестовых данных (4 итерации: валидный вход, неверный пароль, несуществующий пользователь, пустые поля) для DDT-прогона |

## Покрытые тестовые сценарии

### 1. Restful Booker (End-to-End CRUD & Auth)
1. **`01. Auth - Create Token` (`POST /auth`)** - получает токен авторизации, проверяет код ответа `200`, время ответа (`< 3000 мс`) и сохраняет `token` в активное окружение.
2. **`02. Bookings - Create Booking` (`POST /booking`)** - создает новое бронирование, проверяет статус `200` и поля в теле ответа, сохраняет `bookingid` в переменную `{{booking_id}}`.
3. **`03. Bookings - Get Created Booking` (`GET /booking/{{booking_id}}`)** - запрашивает созданную бронь по ID и сверяет данные гостя и даты заезда/выезда.
4. **`04. Bookings - Partial Update (PATCH)` (`PATCH /booking/{{booking_id}}`)** - передает заголовок `Cookie: token={{token}}` вместе с `Content-Type` и `Accept`, частично обновляет `totalprice` и `additionalneeds`, проверяет статус `200` и новые значения.
5. **`05. Bookings - Delete Booking (Cleanup)` (`DELETE /booking/{{booking_id}}`)** - удаляет созданную тестовую бронь с использованием токена (`Cookie: token={{token}}`) и проверяет статус `201 Created` для очистки тестовых данных.
6. **`06. Negative - Get Non-Existent Booking` (`GET /booking/999999999`)** - негативный сценарий: проверяет, что запрос несуществующего ID возвращает статус `404 Not Found`.

### 2. DummyJSON (Contract Testing & Data-Driven)
1. **`Auth - Data-Driven Login ({{caseName}})` (`POST /auth/login`)** - прогоняет 4 сценария из `data/dummyjson-login-data.json`: проверяет успешную выдачу `accessToken` (`200 OK`) для валидного пользователя и сообщения об ошибках (`400 Bad Request`) для неверного пароля, несуществующего логина и пустых полей.
2. **`Products - Contract & JSON Schema Check` (`GET /products/1`)** - проверяет статус `200 OK`, время ответа (`< 1500 мс`) и строгую валидацию структуры ответа, обязательных полей и типов данных по JSON Schema (`tv4.validate`).

## Как запустить

### Вариант 1: Через приложение Postman
1. Импортируйте файлы из папок `collections/` и `environments/` в Postman.
2. Для коллекции **Restful Booker** выберите в правом верхнем углу активным окружение **Restful Booker Public** и нажмите **Run collection**, чтобы выполнить шаги `01 → 06`.
3. Для коллекции **DummyJSON - Contract & Data-Driven Tests** нажмите **Run collection**, в окне **Runner** нажмите **Select File** и прикрепите `data/dummyjson-login-data.json`, после чего запустите прогон.

### Вариант 2: Из терминала через Newman
```bash
npm install -g newman

# Запуск E2E-коллекции Restful Booker
  newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json

# Запуск контрактной и Data-Driven коллекции DummyJSON
  newman run collections/dummyjson-contract-ddt.postman_collection.json \
  -d data/dummyjson-login-data.json
````

### Вариант 3: Автоматический запуск через GitHub Actions

Конфигурация в [`.github/workflows/newman.yml`](https://www.google.com/search?q=.github/workflows/newman.yml) поднимает окружение с Node.js, ставит `newman` и последовательно запускает обе коллекции:
- Автоматически при каждом `push` или `pull_request` в ветку `main`.
- Вручную со вкладки **Actions** в GitHub через кнопку **Run workflow** (`workflow_dispatch`).
