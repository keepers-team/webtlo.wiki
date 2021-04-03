Для запуска web-TLO под управлением ОС Windows рекомендуется использовать WAMP платформу [Open Server](https://ospanel.io/)

### Установка Open Server

Скачиваем дистрибутив с сайта [Open Server](https://ospanel.io/) или [отсюда](https://cloud.mail.ru/public/FKXB/DTVNaPmbG) (рекомендуется).

Запускаем скачанный файл. Выбираем каталог для распаковки дистрибутива (рекомендуется использовать корень любого диска, например, `C:\`, `D:\`). Нажимаем «ОК».

![1](https://user-images.githubusercontent.com/1784545/81086149-d1273100-8f00-11ea-8881-ae6352b841f9.png)

Ожидаем завершения распаковки файлов.

![2](https://user-images.githubusercontent.com/1784545/81086151-d1bfc780-8f00-11ea-8c03-c022521abaee.png)

Переходим в каталог с распакованными файлами.

![3](https://user-images.githubusercontent.com/1784545/81086152-d1bfc780-8f00-11ea-9ad9-0ce4e4e2fde6.png)

Запускаем от имени администратора файл «Open Server x64.exe» или «Open Server x86.exe», в зависимости от архитектуры используемой ОС.

Выбираем предпочитаемый язык интерфейса программы.

![4](https://user-images.githubusercontent.com/1784545/81086155-d2585e00-8f00-11ea-95e6-9c5c2abe0d7a.png)

Соглашаемся на установку «Microsoft Visual C++ Runtime & Patches».

![5](https://user-images.githubusercontent.com/1784545/81086160-d2f0f480-8f00-11ea-8c8a-4e20c52ecc52.png)

Ожидаем...

![6](https://user-images.githubusercontent.com/1784545/81086161-d3898b00-8f00-11ea-96ef-df9390024e3b.png)

Соглашаемся на перезапуск компьютера.

![7](https://user-images.githubusercontent.com/1784545/81086163-d3898b00-8f00-11ea-9ab9-7d13e411e8dd.png)

После перезагрузки снова переходим в каталог `C:\OpenServer\` и запускаем файл Open Server соответствующей архитектуры.

### Распаковка web-TLO

Предварительно удаляем каталог `C:\OpenServer\domains\localhost\`. Скачиваем [архив](https://github.com/berkut-174/webtlo/releases/latest/download/webtlo.zip) с web-TLO и распаковываем его в каталог `C:\OpenServer\domains\`

![8](https://user-images.githubusercontent.com/1784545/81086166-d4222180-8f00-11ea-8b3d-65e6f939bef9.png)

Внутри каталога `C:\OpenServer\domains\webtlo.local\` создаём каталог `data`.

![9](https://user-images.githubusercontent.com/1784545/81086169-d4bab800-8f00-11ea-8a51-6477a3feaf92.png)

### Настройка Open Server

Открываем окно настроек Open Server.

![10](https://user-images.githubusercontent.com/1784545/81086170-d4bab800-8f00-11ea-9431-eddd234266d2.png)

При необходимости ставим флажки «Автозапуск сервера» и «Запускать вместе с Windows». Также рекомендуется снять флажок «Автоматически проверять наличие новых версий».

![11](https://user-images.githubusercontent.com/1784545/81086172-d5534e80-8f00-11ea-9ea6-17fc64819ad3.png)

Переходим на вкладку «Сервер».

![12](https://user-images.githubusercontent.com/1829509/82661139-e14f4800-9c44-11ea-891c-286f285685d2.png)

Если доступ к web-TLO будет осуществляться только с машины, на которой он установлен, то есть локально, тогда укажите в поле «IP-адрес сервера» локальный интерфейс «127.0.0.1». В таком варианте никто кроме вас не сможет подключиться к веб-серверу из локальной сети. Если же вы планируете разместить web-TLO на одной машине, а обращаться к web-TLO будете, в том числе, и с другого устройства по сети, то выберите вариант «все доступные IP», либо укажите конкретный IP-адрес вашего сетевого интерфейса. Посмотреть какой IP-адрес
назначен вашему интерфейсу можно в настройках сетевого подключения.

Переходим на вкладку «Модули».

![13](https://user-images.githubusercontent.com/1784545/81086174-d5ebe500-8f00-11ea-82a0-e1614e2c78b1.png)

Отключите использование MySQL/MariaDB и выберите варианты модулей HTTP и PHP как на снимке.

> **ВНИМАНИЕ!** Для пользователей ОС Windows Vista/XP необходимо выбрать PHP-5.4 и Apache-2.2.

Переходим на вкладку «Алиасы».

![14](https://user-images.githubusercontent.com/1829509/82661143-e2807500-9c44-11ea-9ebb-4439e0bf813f.png)

Здесь вы можете добавить связь «исходный домен → конечный домен». Это может понадобиться в тех случаях, когда вы захотите обращаться к web-TLO не по имени домена `webtlo.local`, а какому-то другому варианту. Например, не http://webtlo.local, а http://127.0.0.1, http://comp2.local или http://192.168.1.20 и т.д. Тогда вам следует добавить эту связь: `127.0.0.1 → webtlo.local`, `comp2.local → webtlo.local`, `192.168.1.20 → webtlo.local`.

Нажимаем «Сохранить» и запускаем сервер.

![15](https://user-images.githubusercontent.com/1784545/81086178-d6847b80-8f00-11ea-94c8-9cb2bc7819c1.png)

Для работы с web-TLO открываем в браузере страницу http://webtlo.local

![16](https://user-images.githubusercontent.com/1784545/81086181-d6847b80-8f00-11ea-8318-2849458b4078.png)

### Решение проблем

#### Невозможно занять порт поскольку он уже используется

Если какая-то программа занимает стандартные порты 80 или 443 и при запуске Open Server появляются ошибки:

![17](https://user-images.githubusercontent.com/1784545/81086182-d71d1200-8f00-11ea-85bc-c0a3f8091aa9.png)

![18](https://user-images.githubusercontent.com/1784545/81086185-d71d1200-8f00-11ea-8c65-fc627e11bb42.png)

То в настройках Open Server следует переопределить стандартные порты. Для этого открываем настройки Open Server, переходим на вкладку «Сервер» и выставляем параметры как на снимке.

![19](https://user-images.githubusercontent.com/1784545/81086187-d7b5a880-8f00-11ea-915f-aaffbd142185.png)

Запускаем Open Server и открываем страницу с web-TLO, принудительно указывая номер порта http://webtlo.local:801, который ввели в настройках.

![20](https://user-images.githubusercontent.com/1784545/81086189-d7b5a880-8f00-11ea-80b9-33bc3b166706.png)

#### Время в журнале отображается некорректно

Если при работе web-TLO в журнале наблюдается «чехарда» со временем:

![21](https://user-images.githubusercontent.com/1784545/81086190-d7b5a880-8f00-11ea-922f-3800aa95066a.png)

Необходимо в настройках PHP указать корректный часовой пояс. Для этого откройте конфигурационный файл php.ini — Open Server → Дополнительно → Конфигурация → PHP-5.3 (вместо 5.3 может быть другая версия)

![22](https://user-images.githubusercontent.com/1784545/81086192-d84e3f00-8f00-11ea-83bd-7aadcbce534b.png)

Добавьте в раздел [Date] необходимый [часовой пояс](https://www.php.net/manual/ru/timezones.php), например:

![23](https://user-images.githubusercontent.com/1784545/81086194-d8e6d580-8f00-11ea-8d55-ec16883ed4e7.png)

Сохраните изменения в файле и перезапустите Open Server.

![24](https://user-images.githubusercontent.com/1784545/81086197-d8e6d580-8f00-11ea-8c80-c9e1c3b7313e.png)

#### Файл `C:\Windows\system32\drivers\etc\hosts` недоступен для записи

![25](https://user-images.githubusercontent.com/1784545/81086198-d8e6d580-8f00-11ea-8d20-78d47d05face.png)

Если при запуске Open Server появляется такое сообщение, необходимо в настройках Open Server на вкладке «Сервер» установить флажок «Не вносить изменения в HOSTS файл».

![26](https://user-images.githubusercontent.com/1784545/81086200-d97f6c00-8f00-11ea-8d63-9573026218a1.png)

Нажать кнопку «Сохранить» и внести необходимые изменения в файл HOSTS вручную. Для этого откройте командную строку от имени администратора и выполните команду (введите текст команды и нажмите Enter):

`echo 127.0.0.1 webtlo.local >> C:\Windows\System32\drivers\etc\hosts`

После внесения всех изменений запустите Open Server.

![15](https://user-images.githubusercontent.com/1784545/81086178-d6847b80-8f00-11ea-94c8-9cb2bc7819c1.png)