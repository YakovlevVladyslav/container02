# lab2

IA2404 Yakovlev Vladyslav 15.02.2026

## Описание Задачи

Виртуализация OS Debian и настройка виртуального HTTP сервера (LAMP)

## Выполнение

### Подготовка VM

Создание виртуального жесткого диска на 8гб:

```
qemu-img create -f qcow2 debian.qcow2 8G
```
- qemu-img - disk image utility
- -f qcow2 - disk copy-on-write v2 dynamically growing format
- 8G max capacity

Установка ОС Debian на виртуальную машину:

```
qemu-system-x86_64 -hda debian.qcow2 -cdrom dvd/debian.iso -boot d -m 2G
```
- qemu-system-x86_64 main CPU x86_64 emulator binary
- -hda debian.qcow2 creates a disk whose type and location depends on the machine type QEMU is emulating, common kind of disk for that machine
- cdrom - attach a virtual CD/DVD drive
- -boot d - boot from cdrom
- -m 2G - allocate 2GB RAM

Далее идет установка через графический интерфейс

```
Имя компьютера: debian;
Хостовое имя: debian.localhost;
Имя пользователя: user;
Пароль пользователя: password;
```
После перезагружаем виртуальную машину. Команда для повторного включения:
```
qemu-system-x86_64 -hda debian.qcow2 -m 2G -smp 2 -device e1000,netdev=net0 -netdev user,id=net0,hostfwd=tcp::1080-:80,hostfwd=tcp::1022-:22
```

- -smp 2 - Symmetric MultiProcessing (2 cores) 
- -device - attach a virtual device, e1000 - model of the virtual NIC

### Установка LAMP

Установка пакетов с root правами
```
su
apt update -y
apt install -y apache2 php libapache2-mod-php php-mysql mariadb-server mariadb-client unzip
```
- -y yes to all prompts
- apache2 open-source HTTP web server
- php - php interpreter, php-common utils
- libapache2-mod-php - package provides php module for the apache2 web server.
- php-mysql - php extensions to connect and interact with MySQL and MariaDB
- mariadb-server - binaries and tools to run the MariaDB database server
- mariadb-client provides the client binaries and tools for connecting to a MariaDB server

Скачивание PhpMyAdmin:

```
wget https://files.phpmyadmin.net/phpMyAdmin/5.2.2/phpMyAdmin-5.2.2-all-languages.zip
```

Скачивание CMS WordPress:
```
wget https://wordpress.org/latest.zip
```

Проверка файлов и распаковка:
```
ls -l
mkdir /var/www
unzip phpMyAdmin-5.2.2-all-languages.zip
mv phpMyAdmin-5.2.2-all-languages /var/www/phpmyadmin
unzip latest.zip
mv wordpress /var/www/wordpress
```

### Создание Базы Данных

Открыть Content Management System:
```
mysql -u root
```

### Создание базы данных:

Создадим базу данных и пользователя
```
CREATE DATABASE wordpress_db;
CREATE USER 'user'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### Настройка конфигурации:

Конфиг БД:
```
nano /etc/apache2/sites-available/01-phpmyadmin.conf

<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot "/var/www/phpmyadmin"
    ServerName phpmyadmin.localhost
    ServerAlias www.phpmyadmin.localhost
    ErrorLog "/var/log/apache2/phpmyadmin.localhost-error.log"
    CustomLog "/var/log/apache2/phpmyadmin.localhost-access.log" common
</VirtualHost>
```

```
nano /etc/apache2/sites-available/02-wordpress.conf

<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot "/var/www/wordpress"
    ServerName wordpress.localhost
    ServerAlias www.wordpress.localhost
    ErrorLog "/var/log/apache2/wordpress.localhost-error.log"
    CustomLog "/var/log/apache2/wordpress.localhost-access.log" common
</VirtualHost>
```

Регистрация конфигураций:
```
/usr/sbin/a2ensite 01-phpmyadmin
/usr/sbin/a2ensite 02-wordpress
```

Настройка local DNS table:

Добавить в файл /etc/hosts строки:
```
127.0.0.1 phpmyadmin.localhost
127.0.0.1 wordpress.localhost
```

### Запуск и тестирование

Проверка имени и конфигурации ядра:
```
uname -a

Вывод:
Linux debian 6.12.69+deb13-amd64 #1 SMP PREEMPT_DYNAMIC Debian 6.12.69-1 (2026-02-08) x86_64 GNU/Linux.
```
Выводом является детальная системная информация об ОС и машине. 
- Linux ядро
- debian имя хоста 
- 6.12.69+deb13-amd64 версия ядра, сборка и архитектурв процессора
- #1 SMP первая сборка ядра, Symmetric Multi-Processing

Перезагрузка apache server:
```
systemctl restart apache2
```
Оба сайта доступны из машины-хоста по адресам:
```
http://wordpress.localhost:1080
http://phpmyadmin.localhost:1080
```
## Ответы на вопросы

1. Каким образом можно скачать файл в консоли при помощи утилиты wget?
```
wget <url path to file>
```

2. Зачем необходимо создавать для каждого сайта свою базу и своего пользователя? 

Для изолирования данных и логики. При ошибке / взломе пострадает только один сайт и одна база данных, а не весь сервер.

3. Как поменять доступ к системе управления БД на порт 1234?

При запуске VM при перебрасывании портов в параметре hostfwd=tcp::1080-:80 указать hostfwd=tcp::1234-:80. Если нужно изменить порт внутри VM, то при запуске указать hostfwd=tcp::1080-:1234 и внутри phpmeadmin.cfg так же указать \<VirtualHost *:1234>

4. Какие преимущества, с вашей точки зрения, даёт виртуализация?

Логическая изоляция процессов на одной машине, отсутствие конфликтов с другими приложениями в настройках/программах при развертывании.

5. Для чего необходимо устанавливать время / временную зону на сервере?

Для корректного логгирования

6. Сколько места занимает установленная вами ОС (виртуальный диск) на хостовой машине?

2,6 GB

7. Какие есть рекомендации по разбиению диска для серверов? Почему рекомендуется так разбивать диск?

Все разделы, куда обычный пользователь имеет права на запись (/home; /tmp; /var/tmp), необходимо вынести в отдельные разделы во имя безопасности, и при переустановке системы файлы пользователей остаются.

/var/log так же стоит вынести в отдельный раздел для отказоустойчивости, т.к. он быстро забивается.

source: https://habr.com/ru/articles/120415/

## Conclusions

Виртуализация это очень круто, изоляция процессов это круто и really convenient.
