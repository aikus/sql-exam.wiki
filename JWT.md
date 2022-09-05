Чтобы начать пользоваться `JWT-токеном` необходимо подключиться к контейнеру `php-cli`, перейти в корневую папку проекта и выполнить следующие команды в консоли:
- `composer install` - устанавливает необходимые `php` пакеты
- `php bin/console lexik:jwt:generate-keypair` - генерирует пару ключей
- `php bin/console cache:clear` - очищает кэш фреймворка

Запрос на авторизацию можно протестировать так:
- под Windows

`curl.exe -X POST -H "Content-Type: application/json" -d '{\"email\":\"user@mail.ru\",\"password\":\"123123\"}' http://localhost:80/api/login`

- под Linux

`curl -X POST -H "Content-Type: application/json" -d '{"email":"user@mail.ru","password":"123123"}' http://localhost:80/api/login`

Проверить всё ли верно настроено можно консольной командой:

`php bin/console lexik:jwt:check-config`

Полезный консольный дебагер:

`php bin/console debug:firewall`

Регистрация:

curl.exe -i -X POST -H "Content-Type: application/json" -d '{\"email\":\"test3@test.test\",\"agreeTerms\":1,\"fio\":\"Test\",\"plainPassword\":\"B5jN2qg774dmmHE\"}' http://localhost/api/register
