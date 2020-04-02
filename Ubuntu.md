На примере дистрибутива Ubuntu 18.04.1 LTS (Bionic Beaver).
Переключаемся на root (предварительно может потребоваться задать
пароль для _root_ — `sudo passwd`):

`su -`

Устанавливаем необходимые пакеты:
```
apt install apache2 libapache2-mod-php php php-curl \
php-mbstring php-sqlite3 php-xml unzip
```
Скачиваем [архив](https://yadi.sk/d/XzUzKt1CJmdbdA) с web-TLO и распаковываем его в каталог `/var/www/`:

`unzip web-TLO-1.0.0.2.zip -d /var/www/`

Создаём файл виртуального хоста:
```bash
cat > /etc/apache2/sites-available/webtlo.local.conf <<EOF
<VirtualHost *:80>
	ServerName webtlo.local
	DocumentRoot /var/www/webtlo.local
	<Directory /var/www/webtlo.local>
		AllowOverride All
		Require local
		Options -Indexes
	</Directory>
</VirtualHost>
EOF
```
> ВНИМАНИЕ! Если необходимо, добавьте после _Require local_ новой
> строкой список IP-адресов, которым разрешён доступ к web-TLO, например,
> _Require ip 192.168.1.33 192.168.1.36_, либо предоставьте доступ всем
> _— Require all granted._


Выключаем хост по умолчанию:

`a2dissite 000-default`

Включаем хост webtlo.local:

`a2ensite webtlo.local`

Включаем поддержку PHP в apache2:

`a2enmod php7.2`

Добавляем в файл `/etc/hosts` новой строкой:

`echo '127.0.0.1 webtlo.local' >> /etc/hosts`

Изменяем права на каталог с дистрибутивом web-TLO:

`chown root: -R /var/www/webtlo.local`

Создаём каталог для пользовательских данных и задаём ему необходимые
права доступа:

`mkdir -p /var/www/webtlo.local/data`

`chown www-data: -R /var/www/webtlo.local/data`

Выполняем перезапуск сервиса apache2:

`service apache2 restart`

Открываем в браузере страницу http://webtlo.local.

![1000020100000431000001D2FD687FA064007E5A](https://user-images.githubusercontent.com/32463123/78280705-2b0f9200-7522-11ea-998a-2192e4e22fa2.png)
