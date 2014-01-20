## Предназначение
Таблица linkoptions(link_id,name,value) предназначена для изменения работы системы для различных линков.
link_id берется как id таблицы [links](links_ru), а name и value из списка ниже.
 
### Список опций
Это список опций основного [модуля](modules_ru). Для опций других модулей см. их документацию.
<table>
<tr><th>Опция</th><th>Тип</th><th>Значение по-умолчанию</th><th>Описание</th></tr>
<tr><td>ignorepktpwd</td><td>логическое</td><td>true</td><td>Игнорировать пароль в заголовке пакетов</td></tr>
<tr><td>packnetmail</td><td>логическое</td><td>false</td><td>Упаковывать нетмейл в zip</td></tr>
<tr><td>packechomail</td><td>логическое</td><td>true</td><td>Упаковывать эхомейл в zip</td></tr>
<tr><td>crashnetmail</td><td>логическое</td><td>true</td><td>Вызывать узел при появлении нового нетмейла</td></tr>
<tr><td>crashechomail</td><td>логическое</td><td>false</td><td>Вызывать узел при появлении нового эхомейла</td></tr>
<tr><td>crashfilemail</td><td>логическое</td><td>false</td><td>Вызывать узел при появлении новых файлов</td></tr>
<tr><td>areaautocreate</td><td>логическое</td><td>false</td><td>Автоматически создать эху, если ее нету на узле</td></tr>
<tr><td>fileautocreate</td><td>логическое</td><td>false</td><td>Автоматически создать фэху, если ее нету на узле</td></tr>
<tr><td>pollbytimeout</td><td>логическое</td><td>true</td><td>Вызывать по [таймеру](config_ru)</td></tr>
<tr><td>areafix</td><td>логическое</td><td>true</td><td>Включен робот areafix</td></tr>
<tr><td>filefix</td><td>логическое</td><td>true</td><td>Включен робот filefix</td></tr>
<tr><td>scriptfix</td><td>логическое</td><td>false</td><td>Включен робот scriptfix</td></tr>
<tr><td>pause</td><td>логическое</td><td>false</td><td>Узел не получает новую почту</td></tr>
<tr><td>level</td><td>целое</td><td>0</td><td>Уровень доступа</td></tr>
<tr><td>groups</td><td>строка</td><td></td><td>Группа доступа</td></tr>
<tr><td>areafixpwd</td><td>строка</td><td>Как на пакеты</td><td>Пароль для робота areafix</td></tr>
<tr><td>scriptfixpwd</td><td>строка</td><td>Как на пакеты</td><td>Пароль для робота scriptfix</td></tr>
<tr><td>filefixpwd</td><td>строка</td><td>Как на пакеты</td><td>Пароль для робота filefix</td></tr>
<tr><td>ouraka</td><td>строка</td><td>Все адреса</td><td>Адрес, которым представляемся при звонке</td></tr>
</table>

Возможные значения опций в зависимости от типа:
* логическое - true или false
* целое - от от INT_MIN до INT_MAX
* строка - строка длинной до 255 символов