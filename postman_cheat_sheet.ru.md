# Шпаргалка по Postman и автопроверкам `pm.test` для QA

🌐 [Read in English](postman_cheat_sheet.md)

Практический справочник для QA-инженеров: области видимости переменных, передача данных между запросами, автопроверки на JavaScript во вкладке **Scripts → Post-response** и запуск коллекций из терминала через Newman.

## 1. Области видимости переменных и приоритет

При обращении к `{{variable_name}}` Postman ищет значение от самой узкой области к самой широкой (более узкая переопределяет широкую):

1. **Local** (`pm.variables.set / get`) - живет только во время выполнения одного запроса или прогона коллекции.
2. **Data** (`pm.iterationData.get`) - данные из внешних CSV/JSON-файлов при запуске через Collection Runner или Newman.
3. **Environment** (`pm.environment.set / get`) - привязаны к выбранному окружению (`dev`, `stage`, `prod`).
4. **Collection** (`pm.collectionVariables.set / get`) - общие для всех запросов внутри одной коллекции.
5. **Global** (`pm.globals.set / get`) - видны во всем рабочем пространстве (использовать осторожно, чтобы не было конфликтов имен).

## 2. Работа с данными и переменными в скриптах

### Безопасный разбор JSON-ответа
```javascript
const json = pm.response.json();
````

### Сохранение токена или ID созданной сущности в Environment

JavaScript

```javascript
pm.environment.set("token", json.token);
pm.environment.set("booking_id", json.bookingid);
```

### Чтение и удаление переменных

JavaScript

```javascript
const baseUrl = pm.environment.get("base_url");
pm.environment.unset("booking_id");
```

### Встроенные динамические переменные (в URL, Headers или Body)

- `{{$guid}}` - случайный UUID v4
- `{{$timestamp}}` - текущая метка времени UNIX в секундах
- `{{$randomInt}}` - случайное целое число от 0 до 1000
- `{{$randomFirstName}}`, `{{$randomLastName}}`, `{{$randomEmail}}` - случайные тестовые данные пользователя

## 3. Типовые автопроверки `pm.test`

### Проверка HTTP-статуса и времени ответа

JavaScript

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Status code is 200 or 201", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

pm.test("Response time is under 2000ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(2000);
});
```

### Проверка заголовков и `Content-Type`

JavaScript

```javascript
pm.test("Content-Type header is JSON", function () {
    pm.response.to.have.header("Content-Type");
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```

### Проверка структуры, типов данных и значений в JSON

JavaScript

```javascript
pm.test("Booking object has expected structure and types", function () {
    const json = pm.response.json();
    pm.expect(json).to.be.an("object");
    pm.expect(json.bookingid).to.be.a("number");
    pm.expect(json.booking.firstname).to.eql("QA_Ivan");
    pm.expect(json.booking.depositpaid).to.be.a("boolean");
    pm.expect(json.booking).to.have.nested.property("bookingdates.checkin", "2026-12-20");
});
```

### Проверка массива в ответе

JavaScript

```javascript
pm.test("Response returns non-empty array of items", function () {
    const list = pm.response.json();
    pm.expect(list).to.be.an("array").and.not.be.empty;
    pm.expect(list[0]).to.have.property("bookingid");
});
```

### Негативная проверка (ожидаемая ошибка)

JavaScript

```javascript
pm.test("Returns 404 Not Found for missing ID", function () {
    pm.response.to.have.status(404);
});
```

## 4. Чек-лист при отладке типовых ошибок

- **`401 Unauthorized` или `403 Forbidden` на `PATCH` / `DELETE`:**
    
    - Проверьте, что в правом верхнем углу выбран активный **Environment** (переменная `{{token}}` не должна подсвечиваться оранжевым).
        
    - Перезапустите запрос `POST /auth`, если токен протух, и убедитесь, что заполнилось `Current value`.
        
    - Проверьте обязательные заголовки: `Content-Type: application/json`, `Accept: application/json` и `Cookie: token={{token}}` (или `Authorization: Bearer {{token}}`).
        
- **Ошибка парсинга JSON (`JSONError: Unexpected token`):**
    
    - Сервер вернул обычный текст или HTML-страницу ошибки (например, `404 Not Found` или `502 Bad Gateway`). Сначала проверяйте статус ответа, а затем вызывайте `pm.response.json()`.
        
- **Безопасный экспорт окружения перед коммитом:**
    
    - Перед загрузкой `.postman_environment.json` в Git очищайте временные значения (`token`, `booking_id`), чтобы не закоммитить токены или секреты.
        

## 5. Полезные команды Newman (CLI)

Bash

```shell
# Запуск коллекции с файлом окружения
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json

# Запуск с остановкой на первом упавшем тесте
newman run collections/restful-booker.postman_collection.json \
  -e environments/restful-booker-prod.postman_environment.json \
  --bail
```
