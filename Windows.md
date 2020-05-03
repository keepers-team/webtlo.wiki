Для запуска web-TLO под управлением ОС Windows рекомендуется
использовать WAMP платформу [Open Server](https://ospanel.io/).

### Установка Open Server ###

Скачиваем дистрибутив с сайта [Open Server](https://ospanel.io/) или [отсюда](https://cloud.mail.ru/public/FKXB/DTVNaPmbG) (рекомендуется).

Запускаем скачанный файл. Выбираем каталог для распаковки
дистрибутива (рекомендуется использовать диск `C:\`). Нажимаем «ОК».

![1](https://user-images.githubusercontent.com/1784545/80926559-bccc2280-8da0-11ea-82e6-c395291e86af.jpg)

Ожидаем завершения распаковки файлов.

![2](https://user-images.githubusercontent.com/1784545/80926562-c190d680-8da0-11ea-9550-4d6e5701bac4.jpg)

Переходим в каталог с распакованными файлами.

![3](https://user-images.githubusercontent.com/1784545/80926564-c2296d00-8da0-11ea-9271-96774c0963f0.jpg)

Запускаем от имени администратора файл «Open Server x64.exe» или
«Open Server x86.exe», в зависимости от архитектуры используемой ОС.

Выбираем предпочитаемый язык интерфейса программы.

![4](https://user-images.githubusercontent.com/1784545/80926565-c2296d00-8da0-11ea-84f9-735183d98559.jpg)

Соглашаемся на установку «Microsoft Visual C++ Runtime & Patches».

![5](https://user-images.githubusercontent.com/1784545/80926566-c2c20380-8da0-11ea-8cfe-7352f399f8d2.jpg)

Ожидаем...

![6](https://user-images.githubusercontent.com/1784545/80926567-c2c20380-8da0-11ea-862a-7df1c39697c1.jpg)

Соглашаемся на перезапуск компьютера.

![7](https://user-images.githubusercontent.com/1784545/80926568-c2c20380-8da0-11ea-8b82-10faf42a31db.jpg)

После перезагрузки снова переходим в каталог `C:\OpenServer\` и запускаем файл Open Server соответствующей архитектуры.


### Распаковка web-TLO ###
Предварительно удаляем каталог `C:\OpenServer\domains\localhost\`.
Скачиваем [архив](https://github.com/berkut-174/webtlo/releases/latest/download/webtlo.zip) с web-TLO и распаковываем его в каталог `C:\OpenServer\domains\`

![8](https://user-images.githubusercontent.com/1784545/80926569-c35a9a00-8da0-11ea-916d-feca80b298bd.jpg)

Внутри каталога `C:\OpenServer\domains\webtlo.local\` создаём каталог `data`.

![9](https://user-images.githubusercontent.com/1784545/80926571-c35a9a00-8da0-11ea-8118-bec0b5918e75.jpg)

### Настройка Open Server ###
Открываем окно настроек Open Server.

![10](https://user-images.githubusercontent.com/1784545/80926572-c3f33080-8da0-11ea-9383-a38c2846de19.jpg)

При необходимости ставим галочку «Автозапуск сервера» и «Запускать
вместе с Windows». Также рекомендуется снять галочку «Автоматически
проверять наличие новых версий».

![11](https://user-images.githubusercontent.com/1784545/80926573-c3f33080-8da0-11ea-90c6-c9caab122059.jpg)

Переходим на вкладку «Сервер».

![12](https://user-images.githubusercontent.com/1784545/80926574-c48bc700-8da0-11ea-8056-282765a3616b.jpg)

Если web-TLO и все торрент-клиенты находятся на одном компьютере,
то в поле «IP-адрес сервера» необходимо выбрать — «127.0.0.1». Если же хоть
один торрент-клиент находится на другой машине в локальной сети, либо к
web-TLO просто нужен доступ с другого компьютера в локальной сети, то в
поле «IP-адрес сервера» нужно внести реальный IP-адрес, назначенный
компьютеру, на котором запущен Open Server. Посмотреть какой IP-адрес
назначен компьютеру можно в настройках сетевого подключения.
Переходим на вкладку «Модули».

![13](https://user-images.githubusercontent.com/1784545/80926575-c48bc700-8da0-11ea-87aa-b2389a718e41.jpg)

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

![14](https://user-images.githubusercontent.com/1784545/80926577-c5245d80-8da0-11ea-930d-33c3303b12f9.jpg)

В любом случае IP-адреса, назначенные на вкладках «Сервер» и
«Алиасы», должны совпадать!
Нажимаем «Сохранить» и запускаем сервер.

![15](https://user-images.githubusercontent.com/1784545/80926579-c5245d80-8da0-11ea-928f-640b93e58a74.jpg)

Для работы с web-TLO открываем в браузере страницу http://webtlo.local.

![16](https://user-images.githubusercontent.com/1784545/80926580-c5245d80-8da0-11ea-8782-c90af2c8668a.jpg)

### Решение проблем ###

#### Невозможно занять порт поскольку он уже используется ####
Если какая-то программа занимает стандартные порты 80 или 443 и при
запуске Open Server появляются ошибки:

![17](https://user-images.githubusercontent.com/1784545/80926581-c5bcf400-8da0-11ea-8b65-49e4ad4ed3cd.jpg)

![18](https://user-images.githubusercontent.com/1784545/80926582-c5bcf400-8da0-11ea-9b75-9b8d030422ac.jpg)

То в настройках Open Server следует переопределить стандартные порты.
Для этого открываем настройки Open Server, переходим на вкладку «Сервер» и
выставляем параметры как на снимке.

![19](https://user-images.githubusercontent.com/1784545/80926583-c6558a80-8da0-11ea-856e-693ac52e84e0.jpg)

Запускаем Open Server и открываем страницу с web-TLO, принудительно
указывая номер порта http://webtlo.local:801, который ввели в настройках.

![20](https://user-images.githubusercontent.com/1784545/80926584-c6558a80-8da0-11ea-8be4-0d9a030698b6.jpg)

#### Время в журнале отображается некорректно ####
Если при работе web-TLO в журнале наблюдается «чехарда» со временем:

![21](https://user-images.githubusercontent.com/1784545/80926585-c6ee2100-8da0-11ea-8198-5d8833575faa.jpg)

Необходимо в настройках PHP указать корректный часовой пояс. Для
этого откройте конфигурационный файл php.ini — Open Server → Дополнительно →
Конфигурация → PHP-5.3 (вместо 5.3 может быть другая версия)вместо 5.3 может быть другая версия)

![22](https://user-images.githubusercontent.com/1784545/80926586-c6ee2100-8da0-11ea-9089-0cb6fb31d9c2.jpg)

Добавьте в раздел [Date] необходимый [часовой пояс](https://www.php.net/manual/ru/timezones.php), например:

![23](https://user-images.githubusercontent.com/1784545/80926588-c6ee2100-8da0-11ea-8821-2a091f792677.jpg)

Сохраните изменения в файле и перезапустите Open Server.

![24](https://user-images.githubusercontent.com/1784545/80926589-c786b780-8da0-11ea-87b6-0a867897cebc.jpg)

#### Файл `C:\Windows\system32\drivers\etc\hosts` недоступен для записи ####

![25](https://user-images.githubusercontent.com/1784545/80926590-c786b780-8da0-11ea-965e-03fe73f9654b.jpg)

Если при запуске Open Server появляется такое сообщение, необходимо в
настройках Open Server на вкладке «Сервер» установить галочку «Не вносить
изменения в HOSTS файл».

![26](https://user-images.githubusercontent.com/1784545/80926591-c81f4e00-8da0-11ea-9b89-fe243debbebe.jpg)

Нажать кнопку «Сохранить» и внести необходимые изменения в файл
HOSTS вручную. Для этого откройте командную строку от имени
администратора и выполните команду (введите текст команды и нажмите Enter):

`echo 127.0.0.1 webtlo.local >> C:\Windows\System32\drivers\etc\hosts`

После внесения всех изменений запустите Open Server.

![27](https://user-images.githubusercontent.com/1784545/80926592-c81f4e00-8da0-11ea-89d1-a95968c8647b.jpg)