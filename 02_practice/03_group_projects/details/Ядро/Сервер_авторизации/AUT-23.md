#### Запрос на `/oauth2/login/github`

Всё аналогично запросу на Яндекс, но на шаге 3:

- `client_id`. Получается путём регистрации `Сервера авторизации` в GitHub ID. НЕ тоже самое, что хранится в данных сессии `s`;
- `redirect_uri`. Равен `https://<app-host>/oauth2/callback/github`. Сюда сервер авторизации пришлёт код для входа после успешной аутентификации или ошибку, в случае отказа. Его нужно указать при регистрации `Сервера авторизации` в GitHub ID;

На шаге 4 название серверной сессии `oauth2_github_id_request:<хэш от (client_id + state)>`.

На шаге 6 делаем перенаправление на GitHub `https://github.com/login/oauth/authorize` (смотрите описание API: [github](https://docs.github.com/ru/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)).
