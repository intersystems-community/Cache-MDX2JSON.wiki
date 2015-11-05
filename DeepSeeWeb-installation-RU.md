## Installation

1. Подразумевается, что MDX2JSON установлен в области mdx2json и работает, если нет следуйте инструкциям в [Readme](https://github.com/intersystems-ru/Cache-MDX2JSON) и [Инструкции по установке](https://github.com/intersystems-ru/Cache-MDX2JSON/wiki/Installation-Guide---RU)
2. Скачайте последний [релиз](https://github.com/intersystems-ru/DeepSeeWeb/releases) DSW (zip архив)
3. Распакуйте его в любую пустую директорию, запишите `путь`
4. В Портале управления системой создайте новое веб-приложение `/dsweb` с настройками: 
  * Имя: /dsweb
  * Группировать по идентификатору: `mdx2json`
  * Разрешенные Методы Аутентификации: Unauthenticated, Password, Login Cookie
  * Путь для cookie сессии: /
  * Физический путь к CSP-файлам: `путь`
5. В Портале управления системой проверьте настройки веб-приложения `/mdx2json`, исправьте при необходимости:
  * Имя: /mdx2json
  * Область: mdx2json
  * Группировать по идентификатору: `mdx2json`
  * Разрешенные Методы Аутентификации: Password, Login Cookie
  * Путь для cookie сессии: /
  * Класс-обработчик MDX2JSON.REST
6. Откройте `http://server:port/dsweb/index.html#/login` в браузере, вам будет предложено залогиниться