## Установка jNode 1.0 на ОС CentOS Linux
### Установка ПО (yum install)
1. Установить java-1.7.0-openjdk ( **yum install java-1.7.0-openjdk** ), проверить версию командой **java -version**

![](http://i.imgur.com/6PXuzEa.png)
![](http://i.imgur.com/knk4GZX.png)

2. Установить mysql-server ( **yum install mysql-server** ), после установки выполнить скрипт **/usr/bin/mysql_secure_installation** и следовать инструкциям на экране. После выполнить команды **chkconfig --level 3 mysqld on** и **service mysqld start**

![](http://i.imgur.com/AETBFfY.png)
![](http://i.imgur.com/jyDRY3L.png)

3. Настроить mysql - создать пользователя и базу. Подключившись к mysql командой mysql -uroot -p, попадаем в консоль клиента mysql и выполняем следующие команды:

> CREATE USER 'jnode'@'localhost';
> SET PASSWORD FOR 'jnode@'localhost' = PASSWORD('jnode');
> CREATE DATABASE jnode CHARACTER SET utf8 COLLATE utf8_general_ci;
> GRANT ALL ON jnode.* TO 'jnode'@'localhost';
> FLUSH PRIVILEGES;

![](http://i.imgur.com/3coOVpC.png)

4. Создать пользователя jnode командой **useradd -m -U jnode** , сделать **su jnode** и **cd**

![](http://i.imgur.com/zyFuQFH.png)

### Установка jNode
Все действия производятся от пользователя _jnode_
* Скачать последний [релиз jNode](https://github.com/kreon/jnode/releases/tag/1.0), например командой **wget https://github.com/kreon/jnode/releases/download/1.0/jnode-1.4-release-multidb-37378bc5.zip -O jnode.zip**

![](http://i.imgur.com/Qo01LzF.png)

* Распаковать командой **unzip -d .. _jnode.zip_**

![](http://i.imgur.com/NCK9gPr.png)

* Отредактировать файл _etc/jnode.nix.conf_ как указано в файле

* Перейди в директорию **bin**, установить права на запуск **chmod u+x run.sh** и запустить **sh run.sh**

* Настроить :-)