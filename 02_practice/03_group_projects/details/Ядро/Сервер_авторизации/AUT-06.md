## Метаданные сервера авторизации

Основной документ: [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414).

Discovery-эндпоинт позволяет получить информацию о сервере авторизации (**метаданные сервера авторизации**) и динамически настроить своё приложение на работу с ним без необходимости прописывать пути к конечным точкам заранее.

В нашем случае `Сервер авторизации` располагается на том же домене, что и само приложение `https://<app-host>` и возвращает информацию о себе по стандартному пути: `https://<app-host>/.well-known/oauth-authorization-server`.

Пример для сервера авторизации Google: https://accounts.google.com/.well-known/oauth-authorization-server.

**Допустимые методы:**

- GET - параметры передаются в строке запроса.

**Параметры запроса:**

Параметров нет.

**Пример запроса:**

```
GET /.well-known/oauth-authorization-server
```

**Ответ:**

```json
{
  "issuer": "https://<app-host>",
  "authorization_endpoint": "https://<app-host>/oauth2/authorize",
  "device_authorization_endpoint": "https://<app-host>/oauth2/device/authorize",
  "token_endpoint": "https://<app-host>/oauth2/token",
  "jwks_uri": "https://<app-host>/oauth2/jwks",

  "response_types_supported": ["code"],
  "response_modes_supported": ["query"],

  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:device_code",
    "urn:ietf:params:oauth:grant-type:token-exchange"
  ],

  "token_endpoint_auth_methods_supported": [
    "none",
    "client_secret_post"
  ],

  "code_challenge_methods_supported": ["S256"],
  "client_id_metadata_document_supported": true,
  
  "scopes_supported": ["mcp:read:write", "core:read:write", "admin:read:write"]
}
```

`"issuer"` - поле содержит имя, а конкретнее URL по которому расположен сервер авторизации. Используется, чтобы проверить, что документ с метаданными пришёл с того URL с которого он был запрошен.

`"authorization_endpoint"` - полный путь по которому приложение отправляет запрос на доступ к ресурсу.

`"device_authorization_endpoint"` - аналог `"authorization_endpoint"`. Применяется, как правило, там, где нет возможности запустить браузер. Например на телевизоре. Запрос отправляется на одном устройстве/программе, а подтверждается на другом.

`"token_endpoint"` -  полный путь, по которому приложение отправляет запрос, чтобы обменять грант (разрешение, полученное от владельца ресурса) на токен доступа к ресурсу. Часто вместе с токеном доступа выдаётся refresh-токен - одноразовый "билет на перевыпуск", с помощью которого клиент получает новый токен доступа, не отправляя пользователя повторно на `"authorization_endpoint"`.

`"jwks_uri"` - полный путь, по которому сервер авторизации размещает информацию о ключах, использованных для подписания токенов, выданных им. Используется, чтобы проверить, что токен, который у вас на руках действительно выдан этим сервером авторизации. Применяется только для токенов в формате jwt.

`"response_types_supported"` -  список значений параметра `response_type`, которые сервер принимает в запросе к `"authorization_endpoint"`. Значение `code` означает authorization code flow: приложение сначала получает одноразовый код, а затем обменяет его на токен доступа в `"token_endpoint"`.

 `"response_modes_supported"` - список способов, которыми сервер доставляет ответ из `"authorization_endpoint"` обратно в приложение. `query` - означает, что параметры содержащие ответ от сервера авторизации добавляются в строку запроса (query string). Если приложение не указывает параметр `response_mode` явно, для `response_type=code` используется значение по умолчанию - `query`.

`"grant_types_supported"` - перечень разрешённых типов грантов, то есть способов получить токен в `"token_endpoint"`:

- `authorization_code` - обмен кода авторизации, полученного через `"authorization_endpoint"`;
- `refresh_token` - обмен refresh-токена на новый токен доступа;
- `urn:ietf:params:oauth:grant-type:device_code` - device flow ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), работает в паре с `"device_authorization_endpoint"`;
- `urn:ietf:params:oauth:grant-type:token-exchange` - обмен одного действительного токена на другой ([RFC 8693](https://datatracker.ietf.org/doc/html/rfc8693)), например когда сервис от имени пользователя обращается к другому сервису.

`"token_endpoint_auth_methods_supported"` - способы, которыми клиент аутентифицируется в `"token_endpoint"`:

- `client_secret_post` - `client_id` и `client_secret` передаются серверу авторизации в теле запроса;
- `none` - клиент не имеет секрета, у него есть только `client_id`, поэтому запрос на `"token_endpoint"` приходит без указания `client_secret`.

`"code_challenge_methods_supported"` - поддерживаемые методы PKCE ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)). Клиент генерирует случайный `code_verifier`, отправляет в `"authorization_endpoint"` его хеш (`code_challenge`), а в `"token_endpoint"` - само значение; сервер сверяет их. `S256` означает, что `code_challenge` вычисляется как `BASE64URL(SHA256(code_verifier))`.

`"client_id_metadata_document_supported"` - нестандартное поле, выходящее за рамки [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414). Значение `true` означает, что сервер принимает в качестве `client_id` не заранее зарегистрированный идентификатор, а HTTPS URL, по которому **клиент** публикует JSON-документ с собственными метаданными. Сервер сам подтягивает документ при первом запросе - это снимает необходимость ручной регистрации каждого клиента у сервера авторизации. Механизм активно используется в экосистеме MCP (Model Context Protocol).

`"scopes_supported"` - список scope - строковых меток прав доступа, которые сервер готов выдать. Клиент запрашивает нужные ему через параметр `scope` в `"authorization_endpoint"` (несколько - через пробел), а сервер решает, какие из них согласовать с владельцем ресурса и включить в итоговый токен. В нашем случае у нас 2 ресурсных сервера: ядро и mcp-сервер. Теоретически для каждого из них можно настроить отдельно доступ на чтение, запись и другие действия, но мы будем выдавать сразу доступ на все действия для простоты.

### Что могло бы быть ещё

В метаданных сервера авторизации часто встречаются другие поля, которые мы сознательно не будем добавлять и реализовывать соответствующий функционал для упрощения задания:

`"registration_endpoint"` - полный путь, по которому клиент может зарегистрироваться на сервере авторизации динамически ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)). Приложение отправляет туда POST-запрос с JSON-документом, описывающим себя (`redirect_uris`, название, тип клиента и т. д.), и в ответ получает `client_id`, а при необходимости - `client_secret`. Это альтернатива ручной регистрации клиентов администратором сервера: удобно, когда к серверу подключается много сторонних приложений. Если сервер не указывает это поле в своих метаданных, то клиент должен выбрать другой способ идентификации. В нашем случае это может быть: предварительная ручная регистрация или отправка CIMD-документа. О поддержке CIMD мы явно указываем через параметр `"client_id_metadata_document_supported"`.

`"revocation_endpoint"` - полный путь, по которому клиент может отозвать выданный ему токен - токен доступа или refresh-токен ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)). Отзыв выполняется методом POST с параметром `token` (и его типом в `token_type_hint`). Токены могут отзываться, например в случае подозрения на их утечку.

`"revocation_endpoint_auth_methods_supported"` - перечень способов аутентификации клиента, допустимых на `"revocation_endpoint"`. Аналог `"token_endpoint_auth_methods_supported"` только для `"revocation_endpoint"`.
