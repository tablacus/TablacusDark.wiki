# COMBOBOX(コンボボックス、リストボックス？)のダークモード対応

![image](https://user-images.githubusercontent.com/5156977/145701992-3693cbc0-722f-43a8-948e-353bdee9e666.png)

テーマを`darkmode_cfd`にするとコンボボックスのボタンなどがダークモードに対応します。

```C++
::SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_cfd" : L"cfd", NULL);
```

![image](https://user-images.githubusercontent.com/5156977/145702044-9605e39a-cf27-4042-8026-ec8602fa3780.png)

その際にサブクラス化してそこで [EDIT](https://github.com/tablacus/TablacusDark/wiki/edit) と同じようにすると入力ボックス等がダークモード化します。
※ダイアログの場合はサブクラス化しないで親ウインドウに WM_CTLCOLOREDIT が飛んできます。

![image](https://user-images.githubusercontent.com/5156977/145702172-8b76d594-36c0-4192-987a-b206a3ecbcb1.png)

次にドロップダウンメニュー等をダークモードに対応します。

![image](https://user-images.githubusercontent.com/5156977/145702183-69c71550-609e-46d9-9fd3-76fef610a1f8.png)

WM_CTLCOLORLISTBOX も WM_CTLCOLOREDIT と同じ処理を行うとダークモードに対応します。

```C++
case WM_CTLCOLORLISTBOX://Combobox
case WM_CTLCOLOREDIT:
	SetTextColor((HDC)wParam, TECL_DARKTEXT);
	SetBkColor((HDC)wParam, TECL_DARKBG);
	SetDCBrushColor((HDC)wParam, TECL_DARKEDITBG);
	return (LRESULT)GetStockObject(DC_BRUSH);
```

![image](https://user-images.githubusercontent.com/5156977/145702206-8b51a37e-61c3-47f1-a2cf-ac70fd8fc0ea.png)

あとはスクロールバーをダークモードに対応させます。
WM_CTLCOLORLISTBOX で `lParam` に `ComboLBox` のウインドウハンドルが入っているのでテーマを`darkmode_explorer`に設定します。
毎回設定すると画面がかなりチラつくので1つのウインドウハンドルに付き1回だけ設定するようにしてください。
私は`std::unordered_map`を使っています。

```C++
std::unordered_map<HWND, HWND> g_umDlgProc;

if (msg == WM_CTLCOLORLISTBOX) {
	if (_AllowDarkModeForWindow) {
		auto itr = g_umDlgProc.find((HWND)lParam);
		if (itr == g_umDlgProc.end()) {
			SetWindowTheme((HWND)lParam, g_bDarkMode ? L"darkmode_explorer" : L"explorer", NULL);
			g_umDlgProc[(HWND)lParam] = hwnd;
		}
	}
}
``` 
※ウインドウを閉じる際にその子孫ウインドウの物は削除しています。

![image](https://user-images.githubusercontent.com/5156977/145702303-b14fb875-9083-4301-ae97-dee0e26bb54f.png)

