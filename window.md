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
