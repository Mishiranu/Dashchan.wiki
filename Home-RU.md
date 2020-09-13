## О программе

Dashchan — клиент имиджборд для Android.

Для работы клиента требуется версия Android 4.1 или выше.

Dashchan не поддерживает имиджборды сам по себе. Поддержка осуществляется при помощи приложений-расширений. Список расширений доступен на [главной странице проекта](/Mishiranu/Dashchan).

* [Список изменений](/Mishiranu/Dashchan/wiki/Changelog-RU)
* [Руководство](/Mishiranu/Dashchan/wiki/Guide-RU)
* [Гайд по автоскрытию](http://i.imgur.com/xd1HzmU.png)
* [Создание расширения](/Mishiranu/Dashchan-Extensions/wiki/Extension-devepment-tutorial)

## Связь с автором

* Email: [fukurou.mishiranu@gmail.com](mailto:fukurou.mishiranu@gmail.com)
* Twitter: [@dashdevelop](https://twitter.com/dashdevelop)
* Reformal: [Dashchan](http://dashchan.reformal.ru)

Также для связи можно использовать систему issues на GitHub.

#### Для желающих пожертвовать

* Яндекс.Деньги: `410012427548780`
* Bitcoin: `15UhL6NghsbhsgkDszNDbtnutcGn771Bbe`

## Воспроизведение WebM

Для работы плеера необходимо установить дополнительные [кодеки](https://github.com/Mishiranu/Dashchan-Extensions/raw/master/update/package/DashchanWebm.apk). После этого в настройках можно включить использование встроенного WebM плеера. Кодеки было решено вынести в отдельный APK, так как их размер превышает размер клиента в 4 раза. Кодеки можно обновлять как и любое расширение через настройки программы.

## Решение проблем

Следует связаться со мной и оставить инструкцию по воспроизведению ошибки. Также следует прикрепить лог, если это возможно. Ниже приведены возможные случаи и способы снятия логов.

#### Приложение вылетает

При вылете приложение сохраняет лог в `Android/data/com.mishiranu.dashchan/errors`.

#### Появляются сообщения "Ошибка расширения" и "Ошибка при загрузке данных"

Необходимо создать директорию `logs` в `Android/data/com.mishiranu.dashchan`. В этой директории будут создаваться логи при возникновении некоторых неисправностей. После создания директории приложение следует перезапустить.