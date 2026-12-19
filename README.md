[![EN](https://user-images.githubusercontent.com/9499881/33184537-7be87e86-d096-11e7-89bb-f3286f752bc6.png)](https://github.com/r57zone/PodcastEasyAndroid/) 
[![RU](https://user-images.githubusercontent.com/9499881/27683795-5b0fbac6-5cd8-11e7-929c-057833e01fb1.png)](https://github.com/r57zone/PodcastEasyAndroid/blob/master/README.RU.md) 
← Choose language | Выберите язык

# Podcast Easy Android
An Android app for playing podcasts and books in audio and video formats. Simply place any audio or video files in the `Podcasts` directory and enjoy listening to or watching your content.

[![Screenshot Light theme](https://github.com/user-attachments/assets/5c06d366-0722-4438-bfaf-69dd1329e8c3)](https://github.com/user-attachments/assets/2a09aac8-f8c1-450a-85af-8a6668e7c1ab)
[![Screenshot Dark theme](https://github.com/user-attachments/assets/fa3879b6-419f-478b-969c-0b9703fa91a8)](https://github.com/user-attachments/assets/10601352-1298-4d02-9f25-57e278fee8a6)

## Features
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

- Support for the following interface languages: English, Russian, Chinese (Simplified and Traditional), Spanish, Portuguese (Brazilian), French, German, Japanese, Arabic, Italian, Korean and Turkish.
- Automatically saves playback progress, allowing you to resume right where you left off.
- Adjustable playback speed.
- Bookmark support. Create bookmarks directly in the app or import your own. Bookmarks are stored in plain text (TXT) files, with each line containing a timestamp and a title in the `Time - Title` format. For example: `19:47 - Element 115`.
  The text file name must match the name of the corresponding audio or video file.
- Built-in video player for video podcasts. If the video doesn't require your constant attention, you can listen to the podcast in the background and tap the video button whenever you want to see what's happening. Double-tap to enlarge the video, and swipe to move it around the screen.
- Sleep timer to stop playback automatically.

## Download
>Version for Android 9+.

**[Download](https://github.com/r57zone/PodcastEasyAndroid/releases)**

## Transferring Audio and Video to a Smartphone over Wi-Fi
1. Install the app [ShareFiles](https://github.com/r57zone/ShareFilesAndroid) and grant it access to your device's files.
2. (Recommended) Assign a static local IP address to your smartphone in your router settings. You can do this by reserving an IP address for the device's MAC address.
3. Open the app and start the FTP server.
4. Tap the FTP server address in the app to generate a ready-to-use link for creating a Windows shortcut. This allows you to access your smartphone's files directly through Windows File Explorer.

   You can also create a shortcut manually:

   Right-click on the Windows desktop → **New → Shortcut** and enter one of the following commands.

   **For anonymous access:**
   ```cmd
   %windir%\explorer.exe ftp://192.168.0.101:3725/Podcasts/```

   **For authenticated access::**
   ```cmd
   %windir%\explorer.exe ftp://login:password@192.168.0.101:3725/Podcasts/
   ```

   Replace the IP address, port, username, and password with the values configured in the app.

5. Add the app's widget to your smartphone's home screen for quick access to FTP server controls.

## Credits
- [Claude AI](https://claude.ai) – for assistance with development.

## Feedback
`r57zone@gmail.com`