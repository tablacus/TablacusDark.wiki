# SysListView32(リストビュー)のダークモード化

![image](https://user-images.githubusercontent.com/5156977/145703505-50a799e1-faf6-4c04-baf4-ee0fa4e96f5d.png)

文字色を`ListView_SetTextColor`で背景色を`ListView_SetTextBkColor`と`ListView_SetBkColor`で設定する。

```C++
#define TECL_DARKTEXT 0xffffff
#define TECL_DARKBG 0x202020

ListView_SetTextColor(hwnd1, g_bDarkMode ? TECL_DARKTEXT : GetSysColor(COLOR_WINDOWTEXT));
ListView_SetTextBkColor(hwnd1, g_bDarkMode ? TECL_DARKBG : GetSysColor(COLOR_WINDOW));
ListView_SetBkColor(hwnd1, g_bDarkMode ? TECL_DARKBG : GetSysColor(COLOR_WINDOW));
```
![image](https://user-images.githubusercontent.com/5156977/145703613-92408101-8cf6-4faf-aee1-ba3fbf5cc51e.png)

ヘッダーをダークモード化

```C++
HWND hHeader = ListView_GetHeader(hwnd1);
if (hHeader) {
	SetWindowTheme(hHeader, g_bDarkMode ? L"darkmode_itemsview" : L"explorer", NULL);
}
```

![image](https://user-images.githubusercontent.com/5156977/145703704-23faa5e2-d54d-47bf-a9b7-d1221415d8c2.png)

ヘッダーの文字を白に変更するにはListViewをサブクラス化してWM_NOTIFYのNM_CUSTOMDRAWで文字色を設定する。

オーナードローする方法もあるがこっちの方がお勧め

```C++
case WM_NOTIFY:
	if (g_bDarkMode) {
		if (((LPNMHDR)lParam)->code == NM_CUSTOMDRAW) {
			LPNMCUSTOMDRAW pnmcd = (LPNMCUSTOMDRAW)lParam;
			if (pnmcd->dwDrawStage == CDDS_PREPAINT) {
				return CDRF_NOTIFYITEMDRAW;
			}
			if (pnmcd->dwDrawStage == CDDS_ITEMPREPAINT) {
				SetTextColor(pnmcd->hdc, TECL_DARKTEXT);
				return CDRF_DODEFAULT;
			}
		}
		DefSubclassProc(hwnd, LVM_SETSELECTEDCOLUMN, -1, 0);
	}
	break;
```
※`DefSubclassProc(hwnd, LVM_SETSELECTEDCOLUMN, -1, 0);`はソートカラムが強調されて白くなるのを抑制するために入れている。

![image](https://user-images.githubusercontent.com/5156977/145703835-40dd8adf-db13-415f-9c42-42104b8cad8f.png)
