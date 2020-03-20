## Что вам нужно?

* Apache 2.4+
* XML-RPC 1.00+
* rTorrent 0.9.7+ собранный с флагом `--with-xmlrpc-c`

## Порядок настройки

Устанавливаем пакеты:
```bash
apt-get install rtorrent apache2
```

Забираем шаблон для конфигурационного файла:
```bash
curl -Ls "https://raw.githubusercontent.com/wiki/rakshasa/rtorrent/CONFIG-Template.md" \
    | sed -ne "/^######/,/^### END/p" \
    | sed -re "s:/home/USERNAME:$HOME:" >~/.rtorrent.rc
mkdir -p ~/rtorrent
```

Задействуем в настройках rTorrent режим демона, правим файл ~/.rtorrent.rc:
```bash
## Run the rTorrent process as a daemon in the background
## (and control via XMLRPC sockets)
system.daemon.set = true
network.scgi.open_port = 127.0.0.1:5000
#network.scgi.open_local = (cat,(session.path),rpc.socket)
#execute.nothrow = chmod,770,(cat,(session.path),rpc.socket)
```

```bash
<VirtualHost *:80>
        ServerName rtorrent.loc
        DocumentRoot /var/www/vhosts/rtorrent
        DirectoryIndex index.html index.php
        CustomLog /var/log/httpd2/rtorrent-access.log common
        ErrorLog /var/log/httpd2/rtorrent-error.log
        ProxyPass /RPC2 scgi://127.0.0.1:5000
        TimeOut 600
        <FilesMatch "\.php$">
            <If "-f %{REQUEST_FILENAME}">
                SetHandler "proxy:fcgi://127.0.0.1:9000"
            </If>
        </FilesMatch>
        <Directory /var/log/httpd2/torrents-access.log>
            AllowOverride all
            Require all granted
            Options +Indexes +FollowSymlinks
        </Directory>
</VirtualHost>
```

```bash
e2dissite default
```

```bash
a2ensite rtorrent.loc
```

Включаем модули:
```bash
a2enmod proxy
a2enmod proxy_scgi
```