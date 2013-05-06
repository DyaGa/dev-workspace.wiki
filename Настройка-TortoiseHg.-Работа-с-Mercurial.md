## Сохраняем логин и пароль Bitbucket'а

Если есть проект на Bitbucket'е, то при каждом пуле TortoiseHg требует ввести пароль. Чтобы избавиться от такой рутины, делаем следующее. 

 1 Открываем глобавльные настройки Mercurial (доступны в TortoiseHg, либо открываем файл `C:\Users\[Ник]\mercurial.ini`) и добавляем:

```
[auth]
bitbucket.prefix = bitbucket
bitbucket.username = [Bitbucket логин]
bitbucket.password = [Пароль]
```

 2 В локальных настройках Mercurial проекта в цекции `[path]` изменяем ссылку по которой клонировали.

Строку:
```
default = https://DyaGa@bitbucket.org/DyaGa/project
```

меняем на: 
```
default = https://bitbucket.org/DyaGa/project
```

Взято отсюда: http://hgtip.com/tips/advanced/2009-10-01-configuring-user-auth-https/

## Файл .hgignore

### Игнорируем все файлы в папке кроме одного

Например, мы хотим игнорировать все файлы в папке `system/tmp` кроме файла `.htaccess`. Для этого прописываем следующие комманды:

```
syntax: glob
system/tmp/**

syntax: regex
^system/tmp/(?!.htaccess$)
```

### Игнорируем только файлы с определенным расширением

Например, необходимо игнорировать только изображения в папке `files/images` и во всех ее подпапках. Прописываем:

```
syntax: glob
files/images/**.{jpg,jpeg,png,gif,JPG,JPEG,PNG,GIF}
```