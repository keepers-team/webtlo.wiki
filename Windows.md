Для запуска web-TLO под управлением ОС Windows рекомендуется
использовать WAMP платформу [Open Server](https://ospanel.io/).

### Установка Open Server ###

Скачиваем дистрибутив с сайта [Open Server](https://ospanel.io/) или [отсюда](https://cloud.mail.ru/public/FKXB/DTVNaPmbG) (рекомендуется).

Запускаем скачанный файл. Выбираем каталог для распаковки
дистрибутива (рекомендуется использовать диск `C:\`). Нажимаем «ОК».

![1](https://user-images.githubusercontent.com/36425649/78809593-d95a8200-79cf-11ea-8883-47db1106d107.png)

Ожидаем завершения распаковки файлов.

![2](https://user-images.githubusercontent.com/36425649/78809706-fd1dc800-79cf-11ea-8422-50f604066e6e.png)

Переходим в каталог с распакованными файлами.

![3](https://user-images.githubusercontent.com/36425649/78809751-0c9d1100-79d0-11ea-9ed7-31da608b1b0c.png)

Запускаем от имени администратора файл «Open Server x64.exe» или
«Open Server x86.exe», в зависимости от архитектуры используемой ОС.

Выбираем предпочитаемый язык интерфейса программы.

![4](https://user-images.githubusercontent.com/36425649/78809784-17f03c80-79d0-11ea-81d0-18f181753243.png)

Соглашаемся на установку «Microsoft Visual C++ Runtime & Patches».

![5](https://user-images.githubusercontent.com/36425649/78809836-2c343980-79d0-11ea-92a5-c9cfd776efe5.png)

Ожидаем...

![6](https://user-images.githubusercontent.com/36425649/78809860-35250b00-79d0-11ea-9c57-488e6903c17e.png)

Соглашаемся на перезапуск компьютера.

![7](https://user-images.githubusercontent.com/36425649/78809880-3eae7300-79d0-11ea-92d1-3e31564d7c49.png)

После перезагрузки снова переходим в каталог `C:\OpenServer\` и запускаем файл Open Server соответствующей архитектуры.


### Распаковка web-TLO ###
Предварительно удаляем каталог `C:\OpenServer\domains\localhost\`.
Скачиваем [архив](https://github.com/berkut-174/webtlo/releases/latest/download/webtlo.zip) с web-TLO и распаковываем его в каталог `C:\OpenServer\domains\`

![8](https://user-images.githubusercontent.com/36425649/78809915-4d952580-79d0-11ea-98ec-3c1eb9a5d7e8.png)

Внутри каталога `C:\OpenServer\domains\webtlo.local\` создаём каталог `data`.

![9](https://user-images.githubusercontent.com/36425649/78809962-5b4aab00-79d0-11ea-8434-80afc383f51f.png)

### Настройка Open Server ###
Открываем окно настроек Open Server.

![10](https://user-images.githubusercontent.com/36425649/78810001-6ac9f400-79d0-11ea-90b2-b6157843500e.png)

При необходимости ставим галочку «Автозапуск сервера» и «Запускать
вместе с Windows». Также рекомендуется снять галочку «Автоматически
проверять наличие новых версий».

![11](https://user-images.githubusercontent.com/36425649/78810024-71f10200-79d0-11ea-9a3e-9c759dd981c0.png)

Переходим на вкладку «Сервер».

![12](https://user-images.githubusercontent.com/36425649/78810026-73bac580-79d0-11ea-9a64-0033f271f86e.png)

Если web-TLO и все торрент-клиенты находятся на одном компьютере,
то в поле «IP-адрес сервера» необходимо выбрать — «127.0.0.1». Если же хоть
один торрент-клиент находится на другой машине в локальной сети, либо к
web-TLO просто нужен доступ с другого компьютера в локальной сети, то в
поле «IP-адрес сервера» нужно внести реальный IP-адрес, назначенный
компьютеру, на котором запущен Open Server. Посмотреть какой IP-адрес
назначен компьютеру можно в настройках сетевого подключения.
Переходим на вкладку «Модули».

![13](https://user-images.githubusercontent.com/36425649/78810099-9056fd80-79d0-11ea-8c42-8deb77246a53.png)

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

![14](https://user-images.githubusercontent.com/36425649/78810102-91882a80-79d0-11ea-8e73-c09e4537858b.png)

В любом случае IP-адреса, назначенные на вкладках «Сервер» и
«Алиасы», должны совпадать!
Нажимаем «Сохранить» и запускаем сервер.

![15](https://user-images.githubusercontent.com/36425649/78810104-9220c100-79d0-11ea-828f-d513b6525b10.png)

Для работы с web-TLO открываем в браузере страницу http://webtlo.local.

![16](https://user-images.githubusercontent.com/36425649/78810410-fb083900-79d0-11ea-9d05-d3061a2f7398.png)

### Решение проблем ###

#### Невозможно занять порт поскольку он уже используется ####
Если какая-то программа занимает стандартные порты 80 или 443 и при
запуске Open Server появляются ошибки:

![17](https://user-images.githubusercontent.com/36425649/78810414-fcd1fc80-79d0-11ea-85d6-6d27dac7c1cc.png)

![18](https://user-images.githubusercontent.com/36425649/78810419-fcd1fc80-79d0-11ea-87b8-f7e56d058ebf.png)

То в настройках Open Server следует переопределить стандартные порты.
Для этого открываем настройки Open Server, переходим на вкладку «Сервер» и
выставляем параметры как на снимке.

![19](https://user-images.githubusercontent.com/36425649/78810421-fd6a9300-79d0-11ea-9bc0-e59093e83459.png)

Запускаем Open Server и открываем страницу с web-TLO, принудительно
указывая номер порта http://webtlo.local:801, который ввели в настройках.

![20](https://user-images.githubusercontent.com/36425649/78810423-fe032980-79d0-11ea-9861-b3089144f54e.png)

#### Время в журнале отображается некорректно ####
Если при работе web-TLO в журнале наблюдается «чехарда» со временем:

![21](https://user-images.githubusercontent.com/36425649/78810545-2a1eaa80-79d1-11ea-9318-b30646b9c170.png)

Необходимо в настройках PHP указать корректный часовой пояс. Для
этого откройте конфигурационный файл php.ini — Open Server → Дополнительно →
Конфигурация → PHP-5.3 (вместо 5.3 может быть другая версия)вместо 5.3 может быть другая версия)

![22](https://user-images.githubusercontent.com/36425649/78810551-2be86e00-79d1-11ea-9e77-586bd0c3ecde.png)

Добавьте в раздел [Date] необходимый [часовой пояс](https://www.php.net/manual/ru/timezones.php), например:

![23](https://user-images.githubusercontent.com/36425649/78810555-2c810480-79d1-11ea-9e7e-7d715969b7fc.png)

Сохраните изменения в файле и перезапустите Open Server.

![24](https://user-images.githubusercontent.com/36425649/78810557-2d199b00-79d1-11ea-990f-dbaf86f27b26.png)

#### Файл `C:\Windows\system32\drivers\etc\hosts` недоступен для записи ####

![25](https://user-images.githubusercontent.com/36425649/78810559-2d199b00-79d1-11ea-9af3-eab2d9681f03.png)

Если при запуске Open Server появляется такое сообщение, необходимо в
настройках Open Server на вкладке «Сервер» установить галочку «Не вносить
изменения в HOSTS файл».

![26](https://user-images.githubusercontent.com/36425649/78810562-2db23180-79d1-11ea-8b38-456355b0f2c5.png)

Нажать кнопку «Сохранить» и внести необходимые изменения в файл
HOSTS вручную. Для этого откройте командную строку от имени
администратора и выполните команду (введите текст команды и нажмите Enter):

`echo 127.0.0.1 webtlo.local >> C:\Windows\System32\drivers\etc\hosts`

После внесения всех изменений запустите Open Server.

![27](https://user-images.githubusercontent.com/36425649/78810564-2e4ac800-79d1-11ea-8562-6ae38e124f70.png)