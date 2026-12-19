[![EN](https://user-images.githubusercontent.com/9499881/33184537-7be87e86-d096-11e7-89bb-f3286f752bc6.png)](https://github.com/r57zone/PodcastEasyAndroid/) 
[![RU](https://user-images.githubusercontent.com/9499881/27683795-5b0fbac6-5cd8-11e7-929c-057833e01fb1.png)](https://github.com/r57zone/PodcastEasyAndroid/blob/master/README.RU.md) 
# Podcast Easy Android
Приложение для прослушивания подкастов и книг в аудио и видео форматах на Android. Просто поместите любые аудио- и видеофайлы в каталог `Podcasts` и наслаждайтесь просмотром и прослушиванием контента. 

[![Скриншот светлая тема](https://github.com/user-attachments/assets/a75582af-ceef-415a-ad0e-e260bb1d35e3)](https://github.com/user-attachments/assets/392e8b96-8740-4adb-95e4-5ba63dfd74c9)
[![Скриншот тёмная тема](https://github.com/user-attachments/assets/4e78b66a-e2e5-4c46-926b-264957b53837)](https://github.com/user-attachments/assets/43d86a13-1462-4201-985f-c2c08af03998)

## Особенности
![flag-united-kingdom](https://github.com/user-attachments/assets/8c03c9b8-d154-466f-b9c4-6ea60278d537)
![flag-russia](https://user-images.githubusercontent.com/9499881/27683795-5b0fbac6-5cd8-11e7-929c-057833e01fb1.png)
![flag-china](https://github.com/user-attachments/assets/16848591-2baf-4300-893b-b95d5249a34e)
![flag-spanish](https://github.com/user-attachments/assets/a892b7ce-d83f-4914-9c54-9ba16c9c9e38)
![flag-brazil](https://github.com/user-attachments/assets/f2544579-81df-43b4-94c5-59c569828182)
![flag-french](https://github.com/user-attachments/assets/57f54331-32a3-4146-823c-4aa85a4c6669)
![flag-germany](https://github.com/user-attachments/assets/11066aa3-7c0d-4507-9df1-cad00fe53fad)
![flag-japan](https://github.com/user-attachments/assets/37cfc183-4de7-4d5a-a698-0da1286a6ee1)
![flag-egypt](https://github.com/user-attachments/assets/44399d0f-f05f-4d44-a4ab-13b6d7ded087)
![flag-saudi-arabia](https://github.com/user-attachments/assets/07d7d133-5a21-4bde-8c37-c1ef3772ac91)
![flag-united-arab-emirates](https://github.com/user-attachments/assets/81d3b610-a2f4-44c9-b2ad-20e4d7cfb2b2)
![flag-italy](https://github.com/user-attachments/assets/692490d6-bc53-446f-99b8-bf2becb8ec0d)
![flag-north-korea](https://github.com/user-attachments/assets/5b315a3d-6ce0-4cbb-b7a3-133ef2bcb2c5)
![flag-south-korea](https://github.com/user-attachments/assets/ed3d3778-9193-444a-85fd-ac5dd7bc91c6)
![flag-turkey](https://github.com/user-attachments/assets/e18e5455-7321-4632-bf3f-19921b42a7ce)

- Поддержка следующих языков интерфейса: английский, русский, китайский (упрощённый и традиционный), испанский, португальский (бразильский), французский, немецкий, японский, арабский, итальянский, корейский и турецкий.
- Автоматически сохраняет позицию воспроизведения, позволяя продолжить с того места, на котором вы остановились
- Возможность изменять скорость воспроизведения.
- Поддержка закладок. Можно создавать закладки прямо в приложении или импортировать собственные. Закладки хранятся в обычных текстовых файлах (txt), где каждая строка содержит время и заголовок в формате `Время - Заголовок`. Например: `19:17 - Любопытно`.
Название текстового файла должно совпадать с названием соответствующего аудио или видеофайла.
- Встроенный просмотр видео для видеоподкастов. Если видео не требует постоянного внимания, можно слушать подкаст в фоновом режиме и при необходимости нажать кнопку видео, чтобы посмотреть происходящее. Двойное нажатие позволяет увеличить видео, а с помощью свайпов его можно перемещать по экрану.
- Таймер автоматической остановки воспроизведения.

## Загрузка
>Поддерживается Android 9+.

**[Загрузить](https://github.com/r57zone/PodcastEasyAndroid/releases)**

## Передача аудио и видео на смартфон по Wi-Fi
1. Установите приложение [ShareFiles](https://github.com/r57zone/ShareFilesAndroid) и предоставьте ему доступ к файлам устройства.
2. (Рекомендуется) Закрепите за смартфоном постоянный локальный IP-адрес в настройках маршрутизатора. Для этого можно использовать привязку IP-адреса к MAC-адресу устройства.
3. Откройте приложение и запустите FTP-сервер.
4. Нажмите на адрес FTP-сервера в приложении, чтобы получить готовую ссылку для создания ярлыка Windows. С её помощью вы сможете открывать файлы смартфона непосредственно в Проводнике Windows.

   Также ярлык можно создать вручную:

   Нажмите правой кнопкой мыши на рабочем столе → **Создать → Ярлык** и укажите одну из следующих команд.

   **Для анонимного доступа:**
   ```cmd
   %windir%\explorer.exe ftp://192.168.0.101:3725/Podcasts/
   ```

   **Для доступа с авторизацией:**
   ```cmd
   %windir%\explorer.exe ftp://login:password@192.168.0.101:3725/Podcasts/
   ```

   Замените IP-адрес, порт, логин и пароль на значения, указанные в приложении.

5. Добавьте виджет приложения на главный экран смартфона для быстрого включения и выключения FTP-сервера.

## Благодарности
- [Claude AI](https://claude.ai) - за помощь в написании.

## Обратная связь
`r57zone@gmail.com`