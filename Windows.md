Для запуска web-TLO под управлением ОС Windows рекомендуется
использовать WAMP платформу [Open Server](https://ospanel.io/).

### Установка Open Server ###

Скачиваем дистрибутив с сайта [Open Server](https://ospanel.io/) или [отсюда](https://cloud.mail.ru/public/FKXB/DTVNaPmbG) (рекомендуется).

Запускаем скачанный файл. Выбираем каталог для распаковки
дистрибутива (рекомендуется использовать диск `C:\`). Нажимаем «ОК».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/1.bmp)

Ожидаем завершения распаковки файлов.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/2.bmp)

Переходим в каталог с распакованными файлами.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/3.bmp)

Запускаем от имени администратора файл «Open Server x64.exe» или
«Open Server x86.exe», в зависимости от архитектуры используемой ОС.

Выбираем предпочитаемый язык интерфейса программы.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/4.bmp)

Соглашаемся на установку «Microsoft Visual C++ Runtime & Patches».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/5.bmp)

Ожидаем...

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/6.bmp)

Соглашаемся на перезапуск компьютера.

![10000201000001AF000000CC6359CBADA6C7ECA7](https://user-images.githubusercontent.com/32463123/78281848-00263d80-7524-11ea-986a-4715e0e45e7d.png)

После перезагрузки снова переходим в каталог `C:\OpenServer\` и запускаем файл Open Server соответствующей архитектуры.


### Распаковка web-TLO ###
Предварительно удаляем каталог `C:\OpenServer\domains\localhost\`.
Скачиваем [архив](https://yadi.sk/d/XzUzKt1CJmdbdA) с web-TLO и распаковываем его в каталог `C:\OpenServer\domains\`

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/8.bmp)

Внутри каталога `C:\OpenServer\domains\webtlo.local\` создаём каталог `data`.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/9.bmp)

### Настройка Open Server ###
Открываем окно настроек Open Server.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/10.bmp)

При необходимости ставим галочку «Автозапуск сервера» и «Запускать
вместе с Windows». Также рекомендуется снять галочку «Автоматически
проверять наличие новых версий».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/11.bmp)

Переходим на вкладку «Сервер».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/12.bmp)

Если web-TLO и все торрент-клиенты находятся на одном компьютере,
то в поле «IP-адрес сервера» необходимо выбрать — «127.0.0.1». Если же хоть
один торрент-клиент находится на другой машине в локальной сети, либо к
web-TLO просто нужен доступ с другого компьютера в локальной сети, то в
поле «IP-адрес сервера» нужно внести реальный IP-адрес, назначенный
компьютеру, на котором запущен Open Server. Посмотреть какой IP-адрес
назначен компьютеру можно в настройках сетевого подключения.
Переходим на вкладку «Модули».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/13.bmp)

>ВНИМАНИЕ! Для пользователей ОС Windows Vista/XP необходимо выбрать
>PHP-5.4 и Apache-2.2.


Переходим на вкладку «Алиасы». Здесь необходимо добавить связь
«исходный домен → конечный домен» и нажать кнопку «Добавить».
Если на предыдущем этапе на вкладке «Сервер» в поле «IP-адрес
сервера» выбран адрес «127.0.0.1», то в алиасы нужно добавить две позиции:
«127.0.0.1 → webtlo.local», «localhost → webtlo.local» (необязатально).
Если же в это поле был введён реальный IP-адрес, назначенный
компьютеру в локальной сети, то в алиасы необходимо добавить связь:
«192.168.1.36 → webtlo.local» (192.168.1.36 заменить на свой адрес).

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/14.bmp)

В любом случае IP-адреса, назначенные на вкладках «Сервер» и
«Алиасы», должны совпадать!
Нажимаем «Сохранить» и запускаем сервер.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/15.bmp)

Для работы с web-TLO открываем в браузере страницу http://webtlo.local.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/16.bmp)

### Решение проблем ###

#### Невозможно занять порт поскольку он уже используется ####
Если какая-то программа занимает стандартные порты 80 или 443 и при
запуске Open Server появляются ошибки:

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/17.bmp)

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/18.bmp)

То в настройках Open Server следует переопределить стандартные порты.
Для этого открываем настройки Open Server, переходим на вкладку «Сервер» и
выставляем параметры как на снимке.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/19.bmp)

Запускаем Open Server и открываем страницу с web-TLO, принудительно
указывая номер порта http://webtlo.local:801, который ввели в настройках.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/20.bmp)

#### Время в журнале отображается некорректно ####
Если при работе web-TLO в журнале наблюдается «чехарда» со временем:

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/21.bmp)

Необходимо в настройках PHP указать корректный часовой пояс. Для
этого откройте конфигурационный файл php.ini — Open Server → Дополнительно →
Конфигурация → PHP-5.3 (вместо 5.3 может быть другая версия)вместо 5.3 может быть другая версия)

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/22.bmp)

Добавьте в раздел [Date] необходимый [часовой пояс](https://www.php.net/manual/ru/timezones.php), например:

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/23.bmp)

Сохраните изменения в файле и перезапустите Open Server.

![10000201000000ED0000014CBDE23B62EA77C87A](https://user-images.githubusercontent.com/32463123/78281741-d0773580-7523-11ea-911b-2c68ca60cd5c.png)


#### Файл `C:\Windows\system32\drivers\etc\hosts` недоступен для записи ####

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/25.bmp)

Если при запуске Open Server появляется такое сообщение, необходимо в
настройках Open Server на вкладке «Сервер» установить галочку «Не вносить
изменения в HOSTS файл».

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/26.bmp)

Нажать кнопку «Сохранить» и внести необходимые изменения в файл
HOSTS вручную. Для этого откройте командную строку от имени
администратора и выполните команду (введите текст команды и нажмите Enter):

`echo 127.0.0.1 webtlo.local >> C:\Windows\System32\drivers\etc\hosts`

После внесения всех изменений запустите Open Server.

![](https://github.com/Teiwaze/WEBTLO-wiki/blob/master/27.bmp)