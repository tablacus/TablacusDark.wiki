# Window 全体のダークモード対応

非公開APIを使ってもダークモード化するのはタイトル バーとメニューだけです。（メニューバー除く）

![image](https://user-images.githubusercontent.com/5156977/145680222-4b90c4c6-70cb-437f-afe3-407acea99517.png)

## WM_ERASEBKGND

まずは背景色を WM_ERASEBKGND で設定します。

```C++
case WM_ERASEBKGND:
	RECT rc;
	GetClientRect(hwnd, &rc);
	FillRect((HDC)wParam, &rc, g_hbrDarkBackground);
	return 1;
```

背景色のブラシはよく使うのであらかじめ作っておきます。
```C++
#define TECL_DARKBG 0x202020
g_hbrDarkBackground = CreateSolidBrush(TECL_DARKBG);
```
![image](https://user-images.githubusercontent.com/5156977/145680265-8c4b41de-2563-4aab-aca1-ae0186d70ae8.png)

## WM_PAINT

MessageBoxダイアログ、SHRunDialog の場合、ボタンの周りなどグレーのバーができます。これを排除するには WM_PAINT を使います。

ダイアログをダーク化しない場合は対応しない方が良いです。

```C++
CHAR pszClassA[MAX_CLASS_NAME];

case WM_PAINT:
	HWND hwndChild;
	hwndChild = NULL;
	BOOL bHandle;
	bHandle = TRUE;
	while (hwndChild = FindWindowEx(hwnd, hwndChild, NULL, NULL)) {
		GetClassNameA(hwndChild, pszClassA, MAX_CLASS_NAME);
		if (bHandle && !PathMatchSpecA(pszClassA, WC_STATICA ";" WC_BUTTONA ";" WC_COMBOBOXA)) {
			bHandle = FALSE;
		}
	}
	if (bHandle) {
		PAINTSTRUCT ps;
		HDC hdc = BeginPaint(hwnd, &ps);
		EndPaint(hwnd, &ps);
	}
	break;
```
![image](https://user-images.githubusercontent.com/5156977/145680300-53fa62b6-e154-4b7c-ae15-50bc461bb426.png)

STATIC、BUTTON、COMBOBOX 以外のコントロールがある場合はデフォルトの処理を行います。
理由は以下のカラー選択ダイアログの様に描画させなければおかしくなるものがあるためです。

![image](https://user-images.githubusercontent.com/5156977/145680341-02fa1f89-a0a4-4b4f-b29b-f2311067af5c.png)


