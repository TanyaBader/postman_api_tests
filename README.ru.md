# Автотесты API в Postman - Restful Booker QA Suite

🌐 [Read in English](README.md)

Коллекция сквозных API-проверок, практический справочник и workflow автоматического запуска для учебного стенда **Restful Booker**: цепочка CRUD-запросов с динамической передачей переменных окружения, автопроверками на JavaScript (`pm.test`), очисткой тестовых данных после прогона, запуском из консоли через Newman и автозапуском в GitHub Actions.

## Структура репозитория

| Путь (RU)                                                                                                                | Путь (EN)                                                                                                                | Описание                                                                                                                                |
| :----------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| [`.github/workflows/newman.yml`](.github/workflows/newman.yml)                                                           | [`.github/workflows/newman.yml`](.github/workflows/newman.yml)                                                           | Workflow GitHub Actions для запуска коллекции через Newman при `push` / `pull_request` в `main` или вручную (`workflow_dispatch`)       |
| [`postman_cheat_sheet.ru.md`](postman_cheat_sheet.ru.md)                                                                 | [`postman_cheat_sheet.md`](postman_cheat)_sheet.md)                                                                      | Шпаргалка для QA: области видимости переменных, типовые проверки `pm.test`, валидация JSON, отладка ошибок `401`/`403` и команды Newman |
| [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json)               | [`collections/restful-booker.postman_collection.json`](collections/restful-booker.postman_collection.json)               | Коллекция Postman v2.1 с 6 последовательными запросами и автопроверками `pm.test`                                                       |
| [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | [`environments/restful-booker-prod.postman_environment.json`](environments/restful-booker-prod.postman_environment.json) | Файл окружения (`base_url`, учетные данные и переменные `token` / `booking_id`)                                                         |

## Покрытые тестовые сценарии

1. **`01. Auth - Create Token` (`POST /auth`)** - получает токен авторизации, проверяет код ответа `200`, время ответа (`< 3000 мс`) и сохраняет `token` в активное окружение.
2. **`02. Bookings - Create Booking` (`POST /booking`)** - создает новое бронирование, проверяет статус `200` и поля в теле ответа, сохраняет `bookingid` в переменную `{{booking_id}}`.
3. **`03. Bookings - Get Created Booking` (`GET /booking/{{booking_id}}`)** - запрашивает созданную бронь по ID и сверяет данные гостя и даты заезда/выезда.
4. **`04. Bookings - Partial Update (PATCH)` (`PATCH /booking/{{booking_id}}`)** - передает заголовок `Cookie: token={{token}}` вместе с `Content-Type` и `Accept`, частично обновляет `totalprice` и `additionalneeds`, проверяет статус `200` и новые значения.
5. **`05. Bookings - Delete Booking (Cleanup)` (`DELETE /booking/{{booking_id}}`)** - удаляет созданную тестовую бронь с использованием токена (`Cookie: token={{token}}`) и проверяет статус `201 Created` для очистки тестовых данных.
6. **`06. Negative - Get Non-Existent Booking` (`GET /booking/999999999`)** - негативный сценарий: проверяет, что запрос несуществующего ID возвращает статус `404 Not Found`.

## Как запустить

### Вариант 1: Через приложение Postman
1. Импортируйте оба файла из папок `collections/` и `environments/` в Postman.
2. В правом верхнем углу выберите активным окружение **Restful Booker Public**.
3. Откройте коллекцию **Restful Booker CRUD & Auth QA Suite** и нажмите **Run collection**, чтобы последовательно выполнить шаги `01 → 06`.

### Вариант 2: Из терминала через Newman
```bash
npm install -g newman
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json
````

### Вариант 3: Автоматический запуск через GitHub Actions

Конфигурация в [`.github/workflows/newman.yml`](.github/workflows/newman.yml) поднимает окружение с Node.js, ставит `newman` и запускает коллекцию:

- Автоматически при каждом `push` или `pull_request` в ветку `main`.
- Вручную со вкладки **Actions** в GitHub через кнопку **Run workflow** (`workflow_dispatch`).
- С флагом `--bail`, чтобы остановить прогон при первой упавшей проверке `pm.test` или ошибке запроса.
