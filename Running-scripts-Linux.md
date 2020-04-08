# Запуск скриптов на Linux

Формируем файл `/etc/cron.d/webtlo`:

```bash
cat > etc/cron.d/webtlo << EOF
10 * * * * root /usr/bin/php /var/www/webtlo.local/cron/update.php
20 1 */7 * * root /usr/bin/php /var/www/webtlo.local/cron/keepers.php
*/15 * * * * root /usr/bin/php /var/www/webtlo.local/cron/control.php
30 * * * * root /usr/bin/php /var/www/webtlo.local/cron/seeders.php
20 5 */7 * * root /usr/bin/php /var/www/webtlo.local/cron/reports.php
EOF
```
где:
* `10 * * * *` — расписание запуска скрипта
* `root` — пользователь, от имени которого запускать скрипт
* `/usr/bin/php` — полный путь до исполняемого файла PHP
* `/var/www/webtlo.local/cron/update.php` — полный путь до запускаемого файла со скриптом

> **ВНИМАНИЕ!** Чтобы узнать полный путь до исполняемого файла PHP, введите в терминале: `which php`.

В предложенном выше варианте скрипт `update.php` будет выполняться каждый час в 10 минут, `keepers.php` — каждые 7 дней в 1 час 20 минут, `control.php` — каждые 15 минут, `seeders.php` — каждый час в 30 минут, `reports.php` — каждые 7 дней в 5 часов 20 минут.

Вы можете задать своё расписание для запуска каждого скрипта, а ненужные скрипты исключить из списка, но настоятельно рекомендуется добавить хотя бы `update.php.`

Также постарайтесь «развести» скрипты, чтобы время выполнения одного из скриптов не пересекалось со временем выполнения другого.