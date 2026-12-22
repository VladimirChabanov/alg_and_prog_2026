## Обработчик запроса на `/login/callback`

`Web-бэкенд` получает ответ от `Сервера авторизации`. Здесь предполагаем, что pre-auth сессия `Web-бэкенда` обязательно начата: без неё мы не могли послать запрос на `Сервер авторизации`.

### Сценарий

`Web-бэкенд` получил запрос.

1. Проверяем наличие в списке кук куки с именем `auth_session_id`. В ней хранится идентификатор pre-auth сессии `Web-бэкенда`.

   - Куки нет. Состояние входа утеряно, продолжать нет возможности. Отвечаем ошибкой и просим удалить куку:

     ```http
     HTTP/1.1 400 Bad Request
     Content-Type: text/html; charset=utf-8
     Set-Cookie: auth_session_id=; Max-Age=0; Path=/login; HttpOnly; Secure
     ```
     
     ```html
     <p>Сессия входа истекла или не найдена.</p>
     <a href="/login">Вернуться к входу</a>
     ```
     
   
2. Обращаемся в `Хранилище состояний` по ключу `auth_session:<auth_session_id>`.

   - Данных нет. Сессия истекла или её не было. Отвечаем как в предыдущем шаге.

3. Проверяем наличие параметра `state`. Мы его отправляли, поэтому `Сервер авторизации` обязан прислать его обратно в неизменном виде.

   - Параметр отсутствует/пустой/продублирован. Возможно, это атака. Удаляем pre-auth сессию `auth_session:<auth_session_id>` и куку `auth_session_id`. Отвечаем:

     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     Set-Cookie: auth_session_id=; Max-Age=0; Path=/login; HttpOnly; Secure
     ```
     
     ```html
     <p>Не удалось выполнить вход. Попробуйте ещё раз.</p>
     <a href="/login">Вернуться к входу</a>
     ```
     

4. Достаём из pre-auth сессии `state` и сравниваем на равенство с `state` из запроса.

   - Значения не равны. Возможно, это атака. Действуем как в предыдущем шаге: удаляем pre-auth сессию и куку, отвечаем той же страницей.

5. Проверяем наличие параметра `error`.

   - Он присутствует. Пользователь не одобрил доступ к своим данным или в запросе была ошибка. Удаляем pre-auth сессию `auth_session:<auth_session_id>` и куку `auth_session_id`. Отвечаем:

     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     Set-Cookie: auth_session_id=; Max-Age=0; Path=/login; HttpOnly; Secure
     ```
     
     ```html
     <!DOCTYPE html>
     <html>
       <head>
         <meta charset="utf-8">
         <title>Авторизация отменена</title>
       </head>
       <body>
         <h1>Вход не выполнен</h1>
         <p>Вы не предоставили доступ приложению.</p>
         <a href="/login">Войти снова</a>
       </body>
     </html>
     ```
     

6. Проверяем наличие параметра `code`.

   - Параметр отсутствует/пустой/продублирован. Обязательный параметр не пришёл. Отвечаем:

     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     Set-Cookie: auth_session_id=; Max-Age=0; Path=/login; HttpOnly; Secure
     ```
     
     ```html
     <!DOCTYPE html>
     <html>
       <head><meta charset="utf-8"><title>Ошибка входа</title></head>
       <body>
         <h1>Что-то пошло не так</h1>
         <p>Не удалось завершить вход: отсутствуют необходимые данные.</p>
         <a href="/login">Войти снова</a>
       </body>
     </html>
     ```
     

7. Выполняем обмен кода на токены: `Web-бэкенд` отправляет POST-запрос на `Сервер авторизации` на `/oauth2/token` и в теле запроса передаёт параметры: `code`, `grant_type` (`authorization_code`), `client_id`, `client_secret`, `code_verifier`, `redirect_uri`, `resource`.

   > `code_verifier` берём из pre-auth сессии: он был сохранён в сценарии "Вход через GitHub или Яндекс", и `Сервер авторизации` сверит его с сохранённым `code_challenge`.
   
   - `Сервер авторизации` ответил ошибкой (`invalid_grant`, `invalid_client` и др.). Все параметры запроса мы сформировали сами, значит это ошибка конфигурации, развёртывания или атака на код. Удаляем pre-auth сессию и куку, отвечаем страницей из шага 6.
   - Ответ `200 OK` с токенами: `access_token`, `token_type`, `expires_in`, `refresh_token`, `scope`. Переходим к следующему шагу.
   
8. Проверяем `access_token`: это JWT, подпись сошлась по ключам из `jwks_uri` (`https://<app-host>/oauth2/jwks`), `iss` равен `https://<app-host>`, `exp` не истёк. Извлекаем claim `sub` - внутренний идентификатор пользователя (`user_id`).

   - Токен не прошёл проверку или `sub` отсутствует/пустой. Все параметры запроса мы сформировали сами, значит это ошибка конфигурации или развёртывания. Отдаём `500 Internal Server Error`. Сценарий завершён.
   
9. `Web-бэкенд` создаёт постоянную сессию:

   - Генерирует случайную строку `session_id` размером 32 байта и кодирует её в Base64URL.

     > Используется как ключ постоянной сессии в хранилище состояний и как кука для браузера.

   - Создаёт запись в `Хранилище состояний` по ключу `session:<session_id>`. Сохраняет: `user_id` (из `sub`), `access_token`, `refresh_token`, `token_type`, `expires_in`, `scope`, `created_at` (текущее время, Unix time) и `expires_at` (текущее время + `expires_in`).

10. Удаляем pre-auth сессию из `Хранилища состояний` по ключу `auth_session:<auth_session_id>`.

11. Отвечаем браузеру:

    - Редирект в личный кабинет `/home` (`302 Found`).
    - Просим запомнить куку: `session_id` равную `session_id` с параметрами `Path=/; HttpOnly; Secure; SameSite=Lax;`. Данная кука будет отправляться браузером на **все** конечные точки.
    - Просим удалить куку: `auth_session_id` - `Set-Cookie` с `Max-Age=0` и `Path=/login`.
