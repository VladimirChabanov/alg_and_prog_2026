## Обработка запроса на `POST /login/device`

Отправили код, получили страницу подтверждения с данными запроса (какой клиент, какие права);

### Сценарий

`Web-бэкенд` получил запрос.

1. Проверяем метод запроса. Допустим только `POST`.
   
   - Запрос пришёл другим методом. Ошибка `405 Method Not Allowed`. Дополнительно добавляется заголовок со списком поддерживаемых методов `Allow: GET, POST`. Тела у ответа нет. Сценарий завершён.

2. Проверяем заголовок `Content-Type`.
   
   - Заголовок отсутствует или значение не строго равно `application/x-www-form-urlencoded`. Ошибка `400 Bad Request`, тело - JSON `{"error": "invalid_request"}`.

3. Проверяем наличие в списке кук куки с именем `session_id`. В ней хранится идентификатор пользовательской сессии `Web-бэкенда`.
   
   - Куки нет. Пользователь не входил на этом устройстве. Отвечаем редиректом на страницу входа:
     
     ```http
      HTTP/1.1 302 Found
     Location: /login
     ```
     
     Тела у ответа нет.
   
4. Проверяем присутствие в теле параметра `user_code`.
   
   - Параметр отсутствует/пустой/продублирован или не соответствует формату `XXXX-XXXX`. Отвечаем страницей ввода кода из шага 4 сценария `GET /login/device` с сообщением над формой: «Проверьте код: он состоит из 8 символов в формате XXXX-XXXX». Сценарий завершён.

5. Получаем токен для `Сервера авторизации`:

   - Проверяем наличие в сессии ключа `as_access_token` (токен доступа для `Сервера авторизации`) и его срок жизни. Ключ есть и не истёк - используем его, обмен пропускаем.

   - Ключа нет или он истёк. Выполняем обмен по сценарию `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`: `subject_token` - `access_token` из сессии, `resource` - ресурс `Сервера авторизации` (`https://<app-host>`). Полученный токен сохраняем в сессию по ключу `as_access_token` со временем жизни из `expires_in` ответа.

     - Обмен не удался. Отвечаем страницей ошибки:
     
       ```http
       HTTP/1.1 500 Internal Server Error
       Content-Type: text/html; charset=utf-8
       ```
       
       ```html
       <p>Что-то пошло не так.</p>
       <a href="/home">Вернуться в личный кабинет</a>
       ```
       
       Сценарий завершён.
   
6. `Web-бэкенд` отправляет GET-запрос на `Сервер авторизации` на `/oauth2/device/confirm` с query-параметром `user_code` и заголовком `Authorization: Bearer <as_access_token>`. Это серверный запрос - браузер в нём не участвует.
   
7. Разбираем ответ `Сервера авторизации`:
   
   - Ответ `200 OK`, `status=pending`. Показываем страницу подтверждения. Достаём из ответа `client_name`, `resource` и `scope`:
      
     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     ```
     
     ```html
     <!DOCTYPE html>
       <html>
       <head>
         <meta charset="utf-8">
         <title>Подтверждение входа</title>
       </head>
       <body>
         <h1>Подтвердите вход</h1>
         <p>Приложение «<client_name>» запрашивает вход для устройства с кодом <user_code>.</p>
         <p>Права: <scope>. Ресурс: <resource>.</p>
         <form method="POST" action="/login/device/confirm">
           <input type="hidden" name="user_code" value="<user_code>">
           <button type="submit" name="action" value="approve">Одобрить</button>
         </form>
         <form method="POST" action="/login/device/confirm">
           <input type="hidden" name="user_code" value="<user_code>">
           <button type="submit" name="action" value="deny">Отклонить</button>
         </form>
       </body>
     </html>
     ```
     
     Сценарий завершён.
     
   - Ответ `400 Bad Request`, `error=invalid_user_code`. Код введён с ошибкой, уже обработан или это перебор. Отвечаем страницей ввода кода из шага 4 сценария `GET /login/device` с сообщением над формой: "Код не найден. Проверьте ввод или запросите новый код на устройстве". Сценарий завершён.
      
   - Ответ `400 Bad Request`, `error=expired_token`. Время жизни кода истекло. Отвечаем страницей ввода кода с сообщением над формой: "Срок действия кода истёк. Запросите новый код на устройстве". Сценарий завершён.
      
   - Ответ `200 OK`, `status=already_approved`. Отвечаем страницей:
      
     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     ```
     
     ```html
     <!DOCTYPE html>
     <html>
       <head><meta charset="utf-8"><title>Вход по коду</title></head>
       <body>
         <h1>Вход уже одобрен</h1>
         <p>Можете вернуться к устройству.</p>
       </body>
     </html>
     ```
     
     Сценарий завершён.
     
   - Ответ `200 OK`, `status=already_denied`. Отвечаем страницей:
      
     ```http
     HTTP/1.1 200 OK
     Content-Type: text/html; charset=utf-8
     ```
     
     ```html
     <!DOCTYPE html>
     <html>
       <head><meta charset="utf-8"><title>Вход по коду</title></head>
       <body>
         <h1>Вход уже отклонён</h1>
         <p>Запросите новый код на устройстве.</p>
       </body>
     </html>
     ```
     
     Сценарий завершён.
     
   - Ошибка `401 Unauthorized`. Токен отозван или часы разошлись.
      
     - Отвечаем страницей ошибки из шага 5. Сценарий завершён.

   - Ответ любого другого вида. Все параметры запроса мы сформировали сами, значит это ошибка конфигурации или развёртывания. Отвечаем страницей ошибки из шага 5. Сценарий завершён.