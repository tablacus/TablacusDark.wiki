# BUTTON(ボタン、チェックボックス、グループボックス等) のダークモード対応

## 通常のボタンとデフォルトのボタン

![image](https://user-images.githubusercontent.com/5156977/145698021-6a0ee267-414e-4852-b362-162903804351.png)

通常のボタンとデフォルトのボタンは標準のダークテーマを持っているので、SetWindowTheme で設定します。

```C++
::SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_explorer" : L"explorer", NULL);
```
※g_bDarkMode にはダークモードの際にTRUEが格納されています。

![image](https://user-images.githubusercontent.com/5156977/145698455-81a19425-ca11-42b8-8f79-f857842412c2.png)

ボタンの枠が太いのを直すには WM_CTLCOLORBTN を [STATIC](https://github.com/tablacus/TablacusDark/wiki/static)と同じ様に処理します。

```C++
case WM_CTLCOLORBTN:
case WM_CTLCOLORSTATIC:
	SetTextColor((HDC)wParam, TECL_DARKTEXT);
	SetBkColor((HDC)wParam, TECL_DARKBG);
	return (LRESULT)g_hbrDarkBackground;
```

![image](https://user-images.githubusercontent.com/5156977/145698508-fb5f0887-0839-4d66-ac2b-622cea8538c0.png)

## チェックボックス、グループボックス等

チェックボックス、グループボックス等は標準のダークテーマを持っていないので文字が黒くなって非常に見にくくなります。

`BS_DEFPUSHBUTTON` < **見にくくなるチェックボックス等** < `BS_OWNERDRAW`

![image](https://user-images.githubusercontent.com/5156977/145700360-db58efba-1a89-4151-baf6-5d80edb4c36f.png)

### 対策方法1

テキストを画像化

テキストをビットマップ化してボタンのウインドウスタイルをBS_BITMAPにしてビットマップ画像を送ります。

ビットマップ画像はウインドウを閉じるときに解放してください。
```C++
::SetWindowLong(hwnd1, GWL_STYLE, (dwStyle | BS_BITMAP));
::SendMessage(hwnd1, BM_SETIMAGE, IMAGE_BITMAP, (LPARAM)hBM); 
```

![image](https://user-images.githubusercontent.com/5156977/145700443-7a554b8c-30bf-4c27-a126-6719b9c1c9a1.png)

### 対策方法2

テーマを効かなくする

テーマを効かなくすると STATIC と同じ処理で文字の色を変えることができるようになります。
```C++
::SetWindowTheme(hwnd1, L"", L"");
```

![image](https://user-images.githubusercontent.com/5156977/145700532-493443a6-540d-428e-a5cb-0b578de81cda.png)

### 対策方法3

サブクラス化して自前で実装

以上３つの方法があります。


