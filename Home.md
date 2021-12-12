# Windowsデスクトップアプリのダークモードの対応方法

私が行っているダークモードの対応方法です。試行錯誤しなからやっているので間違っている部分があるかも

* [ダークモード関連の非公開API](https://github.com/tablacus/TablacusDark/wiki/api)
* [Window 全体のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/window)
* [STATIC (テキスト、画像等)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/static)
* [BUTTON (ボタン、チェックボックス、グループボックス等)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/button)
* [EDIT (入力ボックス)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/edit)
* [COMBOBOX(コンボボックス、リストボックス？)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/combobox)
* [SysTreeView32(ツリービュー)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/treeview)
* [SysListView32(リストビュー)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/listview)
* [SysTabControl32(タブコントロール)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/tabcontrol)
* [msctls_statusbar32(ステータスバー)のダークモード対応](https://github.com/tablacus/TablacusDark/wiki/statusbar)
* [ライトモード・ダークモード切り替え時の処理](https://github.com/tablacus/TablacusDark/wiki/switch)

タブコントロールとステータスバーは自前で描画という形になっているので、自作のアプリならばタブやステータスバーは対応しているコントロールに置き換えちゃうのも良さそうな気がします。