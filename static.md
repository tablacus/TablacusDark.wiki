# STATIC(テキスト、画像等) のダークモード対応

文字や画像を表示する基本的なコントロールのダークモード対応

![image](https://user-images.githubusercontent.com/5156977/145680300-53fa62b6-e154-4b7c-ae15-50bc461bb426.png)

文字や画像のバックが調整するには  WM_CTLCOLORSTATIC を使います。

```C++
#define TECL_DARKTEXT 0xffffff
#define TECL_DARKBG 0x202020

case WM_CTLCOLORSTATIC:
	SetTextColor((HDC)wParam, TECL_DARKTEXT);
	SetBkColor((HDC)wParam, TECL_DARKBG);
	return (LRESULT)g_hbrDarkBackground;
```

![image](https://user-images.githubusercontent.com/5156977/145698021-6a0ee267-414e-4852-b362-162903804351.png)

文字色を SetTextColor、背景色を SetBkColor で指定し、背景色のブラシを返します。