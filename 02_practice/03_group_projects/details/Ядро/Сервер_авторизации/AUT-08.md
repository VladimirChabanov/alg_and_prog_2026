## Обработка запроса на `POST /admin/clients`

Сюда приходят запросы на регистрацию нового клиента на `Сервере авторизации`. Клиент создаётся сразу в активном состоянии (`active: true`), `response_types` и `token_endpoint_auth_method` вычисляются из `client_type` и в запросе не принимаются. `client_secret` в ответе показывается ровно один раз, в БД сохраняется только хэш.

**Допустимые методы:**

- POST - тело запроса в формате JSON.

**Заголовки запроса:**

|Заголовок|Обязательность|Описание|
|---|---|---|
|`Authorization`|Обязательный|`Bearer <access_token>`. Токен должен содержать scope `admin:read:write`, пользователь должен быть админом сервера авторизации|
|`Content-Type`|Обязательный|`application/json`|

**Параметры запроса (тело JSON):**

| Параметр         | Обязательность | Описание                                                     |
| ---------------- | -------------- | ------------------------------------------------------------ |
| `client_name`    | Обязательный   | Человекочитаемое название, показывается на экране согласия. Непустая строка |
| `client_type`    | Обязательный   | Только `confidential` или `public`. Значение `cimd` недопустимо - CIMD-клиенты не регистрируются, их идентификатор - это HTTPS URL метаданного документа |
| `redirect_uris`  | Обязательный   | Непустой массив URI. Схема - только `https`, кроме loopback-адресов (`127.0.0.1`, `localhost`) - для них допустим `http`. Дубликаты внутри массива запрещены |
| `grant_types`    | Обязательный   | Непустое подмножество поддерживаемых: `authorization_code`, `refresh_token`, `urn:ietf:params:oauth:grant-type:device_code`, `urn:ietf:params:oauth:grant-type:token-exchange` |
| `allowed_scopes` | Обязательный   | Непустое подмножество из: `core:read:write`, `mcp:read:write`, `admin:read:write` |
| `description`    | Опциональный   | Описание для админ-интерфейса                                |

**Пример запроса:**

```http
POST /admin/clients HTTP/1.1
Host: app.com
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "client_type": "confidential",
  "client_name": "Web-бэкенд приложения",
  "redirect_uris": ["https://app.com/login/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "allowed_scopes": ["core:read:write"],
  "description": "Серверная часть основного приложения"
}
```

**Успешный сценарий:**

Ответ `201 Created`. Тело - JSON-объект созданного клиента, включая `client_id` и `client_secret`. Секрет в этом ответе показывается один раз, повторно получить его невозможно (только перегенерация через `POST /admin/clients/{client_id}/client-secret`).

**Возможные варианты ошибок:**

| Код                          | Когда возникает                                                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `405 Method Not Allowed`     | Метод отличный от `POST`. Тело - произвольное, дополнительно заголовок `Allow: POST`                                                         |
| `401 Unauthorized`           | Заголовок `Authorization` отсутствует, некорректен, токен не найден или истёк                                                                |
| `403 Forbidden`              | Токен без scope `admin:read:write` или пользователь не является админом сервера авторизации                                                  |
| `415 Unsupported Media Type` | `Content-Type` отличный от `application/json`                                                                                                |
| `400 Bad Request`            | Тело не является корректным JSON, пусто или не соответствует валидации полей. Тело - JSON с описанием ошибки: `{"error_description": "..."}` |

### Сценарий

Сервер авторизации получил запрос.

1. `Сервер авторизации` проверяет присутствие заголовка `Authorization` в запросе.

   - Заголовок `Authorization` отсутствует. Ошибка `401 Unauthorized` `{"error_description": "Требуется аутентификация"}`. Дополнительно устанавливаем заголовок `WWW-Authenticate: Bearer`.

2. `Сервер авторизации` проверяет данные переданные в заголовке `Authorization`.

   - Заголовок не по формату `Bearer <токен>`. Ошибка `401 Unauthorized` `{"error_description": "Требуется аутентификация"}`. Дополнительно устанавливаем заголовок `WWW-Authenticate: Bearer error="invalid_token"`.

   - Токен отсутствует/не jwt/не валидная подпись/истёк. Ошибка `401 Unauthorized` `{"error_description": "Требуется аутентификация"}`. Дополнительно устанавливаем заголовок `WWW-Authenticate: Bearer error="invalid_token"`.

3. `Сервер авторизации` проверяет список `scope` токена.

   - Scope `admin:read:write` отсутствует. Ошибка `403 Forbidden` `{"error_description": "Недостаточно прав"}`.

     > Значит клиенту через который работает пользователь запрещено получать доступ к серверу авторизации с правами админа или клиент не запросил соответствующий доступ по какой-то причине.

4. `Сервер авторизации` проверяет присутствие у пользователя роли `admin` по `user_id` из токена.

   - Обращаемся в базу данных и получаем значение поля `system_role` для пользователя с `user_id` взятым из токена.

   - Значение `system_role` не равно `admin`. Ошибка `403 Forbidden` `{"error_description": "Недостаточно прав"}`.

     > Даже если клиенту через который работает пользователь разрешено получать доступ к серверу авторизации с правами админа, возможно у самого пользователя нет админских прав.

5. `Сервер авторизации` проверяет заголовок запроса `Content-Type`.

   - Значение отлично от `application/json`. Ошибка `415 Unsupported Media Type` `{"error_description": "Ожидается application/json"}`.

6. `Сервер авторизации` читает тело запроса и разбирает его как JSON.

   - Тело пустое или не является корректным JSON. Ошибка `400 Bad Request` `{"error_description": "Некорректный JSON"}`.

   > Если будут дублирование полей в документе, то это некорректный JSON, поэтому вылетим на этом этапе. Дальше проверять дублирование не нужно. Но придется проверять тип поля, т.к. в  JSON допускаются не только строки.

7. `Сервер авторизации` проверяет поле `"client_type"`.

   - Параметр отсутствует/пустой/не является строкой или значение не из списка: `"confidential"`, `"public"`. Ошибка `400 Bad Request` `{"error_description": "client_type должен быть confidential или public"}`.
   
8. `Сервер авторизации` проверяет поле `"client_name"`.

   - Параметр отсутствует/пустой/не является строкой. Ошибка `400 Bad Request` `{"error_description": "client_name обязателен"}`.

9. `Сервер авторизации` проверяет поле `"redirect_uris"`.

   - Параметр отсутствует или не является массивом. Ошибка `400 Bad Request` `{"error_description": "redirect_uris обязателен и должен быть массивом"}`.
     
   - Массив пуст. Ошибка `400 Bad Request` `{"error_description": "redirect_uris не может быть пустым"}`.
     
   - Есть дубликаты внутри массива. Ошибка `400 Bad Request` `{"error_description": "redirect_uris содержит дубликаты"}`.
     
   - Хотя бы один URI не является абсолютным URI, схема не `https`, либо схема `http`, но хост не `127.0.0.1` и не `localhost`. Ошибка `400 Bad Request` `{"error_description": "redirect_uris: разрешены https-URI и http-URI только для loopback-адресов"}`.

     > `http` для loopback нужен для десктопных клиентов и агентов (например, VS Code редиректит на `http://127.0.0.1:<порт>/`). Порт в loopback-URI разрешён любой и не проверяется: нативные приложения берут случайный свободный порт.

10. `Сервер авторизации` проверяет поле `"grant_types"`.

    - Параметр отсутствует или не является массивом. Ошибка `400 Bad Request` `{"error_description": "grant_types обязателен и должен быть массивом"}`.
      
    - Массив пуст. Ошибка `400 Bad Request` `{"error_description": "grant_types не может быть пустым"}`.
      
    - Есть дубликаты внутри массива. Ошибка `400 Bad Request` `{"error_description": "grant_types содержит дубликаты"}`.
      
    - Хотя бы одно значение не из списка: `"authorization_code"`, `"refresh_token"`, `"urn:ietf:params:oauth:grant-type:device_code"`, `"urn:ietf:params:oauth:grant-type:token-exchange"`. Ошибка `400 Bad Request` `{"error_description": "grant_types содержит неподдерживаемый грант"}`.
      
    - Присутствует `"refresh_token"`, но отсутствует `"authorization_code"`. Ошибка `400 Bad Request` `{"error_description": "refresh_token требует authorization_code"}`.

11. `Сервер авторизации` проверяет поле `"allowed_scopes"`.

    - Параметр отсутствует/продублирован или не является массивом. Ошибка `400 Bad Request` `{"error_description": "allowed_scopes обязателен и должен быть массивом"}`.
      
    - Массив пуст. Ошибка `400 Bad Request` `{"error_description": "allowed_scopes не может быть пустым"}`.
      
    - Есть дубликаты внутри массива. Ошибка `400 Bad Request` `{"error_description": "allowed_scopes содержит дубликаты"}`.
      
    - Хотя бы одно значение не из списка: `core:read:write`, `mcp:read:write`, `admin:read:write`. Ошибка `400 Bad Request` `{"error_description": "allowed_scopes содержит неизвестный scope"}`.

12. `Сервер авторизации` проверяет `"description"`.

    - Параметр отсутствует. Допустимый вариант. Устанавливаем пустое значение.

    - Параметр присутствует, но не является строкой. Ошибка `400 Bad Request` `{"error_description": "description должен быть строкой"}`.

13. `Сервер авторизации` вычисляет значения из `"client_type"`:

    - `"confidential"`, значит `"token_endpoint_auth_method" = "client_secret_post"`.
    
    - `"public"`, значит `"token_endpoint_auth_method" = "none"`.

    - Поле `"response_types" = ["code"]` всегда.

14. `Сервер авторизации` генерирует `"client_id"` - 32 случайных байта, закодированные в Base64URL без padding.

15. `Сервер авторизации` генерирует `"client_secret"` в зависимости от `"client_type"`:

    - `"confidential"`, значит - 32 случайных байта, закодированные в Base64URL без padding. Значение хэша `"client_secret"` сохраняется в `"client_secret_hash"`.

    - `"public"`, значит секрет не генерируем, а `"client_secret_hash" = null`.

16. Данные соответствующие модели клиента описанной в [AUT-01](./AUT-01.md) сохраняются в базу данных `Сервера авторизации`. При этом значение `"active" = true`, а `created_at`, `updated_at` устанавливаем в текущее время.

    - В базе данных уже существует `client_id` и запись добавить не удалось. Маловероятно, но значит произошла коллизия. Генерируем `client_id` повторно и повторяем этот шаг.

17. `Сервер авторизации` отвечает: `201 Created`. Тело - JSON-объект клиента: все сохранённые поля (кроме `client_secret_hash`), включая `client_id` и `client_secret`. При этом `client_secret` отправляется только один раз и только в этом сценарии.