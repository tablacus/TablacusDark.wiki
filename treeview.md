# SysTreeView32(ツリービュー)のダークモード対応

![image](https://user-images.githubusercontent.com/5156977/145702705-0fa7ee37-66fc-4ed8-8eff-11b0b0497df6.png)

文字色を`TreeView_SetTextColor`で背景色を`TreeView_SetBkColor`で設定します。

```C++
TreeView_SetTextColor(hwnd1, g_bDarkMode ? TECL_DARKTEXT : GetSysColor(COLOR_WINDOWTEXT));
TreeView_SetBkColor(hwnd1, g_bDarkMode ? TECL_DARKBG : GetSysColor(COLOR_WINDOW));
```

![image](https://user-images.githubusercontent.com/5156977/145702859-4ae711c8-7411-4a4a-8268-27f9d8c577b6.png)


テーマを`darkmode_explorer`にすると選択項目やスクロールバーがダークモードに対応します。
```C++
SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_explorer" : L"explorer", NULL);
```

![image](https://user-images.githubusercontent.com/5156977/145702622-86505635-2f1e-4b15-9b88-61e7b084594e.png)
