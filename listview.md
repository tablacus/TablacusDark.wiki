# SysListView32(リストビュー)のダークモード対応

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

グループの部分やスクロールバーをダークモードに対応させる方法

## 1. darkmode_itemsviewを使う
```js
SetWindowTheme(hwnd,  L"darkmode_itemsview", NULL);
```
![itemsview](https://user-images.githubusercontent.com/5156977/144851671-06850cdb-e9ac-4a72-b7ad-f2dce56cc9ea.png)

* ◎選択はグレーで良い感じ。（プログラム名の所のグレーはマウスホーバー）
* ◎グループがちゃんと読める
* △スクロールバーがライトモード

スクロールバー以外は理想的

## 2. dakemode_explorer を使う
```js
SetWindowTheme(hwnd,  L"darkmode_itemsview", NULL);

```
![darkmode_explorer](https://user-images.githubusercontent.com/5156977/144852225-2dfe3294-014e-4ba9-85c2-42ac2c088fee.png)

* 〇選択の部分がクラシックスタイル（一行選択じゃない場合は長さが異なる・マウスホーバーなし）
* △グループが青で読みにくい
* ◎スクロールバーがダークモード

グループ使わなければアリ

## 3. AllowDarkModeForWindow してから explorer を使う
```js
_AllowDarkModeForWindow(hwnd1, TRUE);
SetWindowTheme(hwnd, L"explorer", NULL);
```
![allow_explorer](https://user-images.githubusercontent.com/5156977/144852902-2ef98787-56c9-456f-a709-139f42577a5e.png)

* △選択がちょっと見にくい
* △グループが青で読みにくい
* ◎スクロールバーがダークモード

もうちょい

## 4. Tablacus Explorer方式
3.にカスタムドローでグループを調整し、CDDS_ITEMPREPAINT で 背景をFillRectする
3の方法は選択部分が半透明で描画されるので背景色を先に変えると影響されます。

![tablacus](https://user-images.githubusercontent.com/5156977/144852732-a6542046-6219-4afb-837b-ed4876428862.png)

* 〇選択もそこそこ
* ◎グループがちゃんと読める
* ◎スクロールバーがダークモード

## 5. IAT Hook で 1.のdarkmode_itemsviewのスクロールバーをダークモードに

こちらのページで行っている方法。

https://github.com/ysc3839/win32-darkmode

見た目はすごい良い感じだけど、IAT Hookはちょっと敷居が高い
