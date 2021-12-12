# コンボボックスのダークモード化

![image](https://user-images.githubusercontent.com/5156977/145701992-3693cbc0-722f-43a8-948e-353bdee9e666.png)

テーマを`darkmode_cfd`にするとコンボボックスのボタンなどがダークモードに対応します。

```C++
::SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_cfd" : L"cfd", NULL);
```

![image](https://user-images.githubusercontent.com/5156977/145702044-9605e39a-cf27-4042-8026-ec8602fa3780.png)
