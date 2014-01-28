## Установка jNode 1.0 на ОС CentOS Linux
### Установка ПО (yum install)
* Установить java-1.7.0-openjdk ( **yum install java-1.7.0-openjdk** ), проверить версию командой j**ava -version**
![](http://i.imgur.com/6PXuzEa.png)
![](http://i.imgur.com/knk4GZX.png)
* Установить mysql-server ( **yum install mysql-server** ), после установки выполнить скрипт **/usr/bin/mysql_secure_installation** и следовать инструкциям на экране (<ENTER>, новый пароль от mysql 2 раза, y на все вопросы ). После выполнить команды **chkconfig --level 3 mysqld on** и **service mysqld start**
![](http://i.imgur.com/AETBFfY.png)
* Настроить mysql - создать пользователя и базу. Под
* Создать пользователя и перейти в него

### Установка jNode
* Скачать последний [релиз jNode](https://github.com/kreon/jnode/releases/tag/1.0)