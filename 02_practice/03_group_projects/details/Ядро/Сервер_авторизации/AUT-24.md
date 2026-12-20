
#### Запрос на `/oauth2/callback/github`

Всё аналогично запросу на `/oauth2/callback/yandex` с поправкой на обмен данными с GitHub (смотрите описание API: [github](https://docs.github.com/ru/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps)) и названия сессии `oauth2_github_id_request:<хэш от (client_id + state)>`.

