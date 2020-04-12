## Устанавливаем Transmission на CentOS 7
Включаем EPEL репозиторий в системе:
```
yum install epel-release
yum -y update
```
Устанавливаем Transmission:
```
yum install transmission-cli transmission-common transmission-daemon
```
Добавляем в автозагрузку:

## Настраиваем Transmission
Редактируем конфигурационный файл `settings.json`:
```
nano /var/lib/transmission/.config/transmission-daemon/settings.json
```
Теперь редактируем настройки как вам понравится, и не забываем сохраняться
```
"rpc-authentication-required": true,
"rpc-enabled": true,
"rpc-password": "mypassword",
"rpc-username": "mysuperlogin",
"rpc-whitelist-enabled": false,
"rpc-whitelist": "0.0.0.0",
```
После перезагрузки он захешируется и станет нечитабельным.

Внимание изменения файла сохраняются только при отключенном сервисе.

Запускаем Transmission:
```
systemctl start transmission-daemon
```
Клиент Transmission по умолчанию доступен по HTTP на порту 9091. Открываем браузер и переходим по `http://ВАШ IP:9091/` вводим логин и пароль который указали в конфиге. После авторизации попадаем в панель управления. Если сайт будет недоступен, проверьте настройки `firewall`.