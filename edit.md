EDIT (入力ボックス)のダークモード対応

![image](https://user-images.githubusercontent.com/5156977/145700857-e1683179-b250-4f6a-97c3-369c8b3fd824.png)

背景色と文字色を変更するには WM_CTLCOLOREDIT を [STATIC](https://github.com/tablacus/TablacusDark/wiki/static) みたいな感じで処理します。

```C++
#define TECL_DARKTEXT 0xffffff
#define TECL_DARKBG 0x202020
#define TECL_DARKEDITBG 0x181818

case WM_CTLCOLOREDIT:
	SetTextColor((HDC)wParam, TECL_DARKTEXT);
	SetBkColor((HDC)wParam, TECL_DARKBG);
	SetDCBrushColor((HDC)wParam, TECL_DARKEDITBG);
	return (LRESULT)GetStockObject(DC_BRUSH);
```
STATICと背景色を変えています。

![image](https://user-images.githubusercontent.com/5156977/145700905-fc474831-e615-4326-95b5-6ee49869714d.png)

枠線がちょっと目立つので1行の場合はテーマを`darkmode_cfd`にします。

```C++
if (GetWindowLong(hwnd1, GWL_STYLE) & ES_MULTILINE) {
	::SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_explorer" : L"explorer", NULL);
} else {
	::SetWindowTheme(hwnd1, g_bDarkMode ? L"darkmode_cfd" : L"cfd", NULL);
}
```

![image](https://user-images.githubusercontent.com/5156977/145700792-5f12beed-4f5a-493b-9064-2b8bf6e67440.png)

複数行の場合、`darkmode_explorer`にする理由は`darkmode_cfd`だとスクロールバーがダークモードに対応していないからです。

