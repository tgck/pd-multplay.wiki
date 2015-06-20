`dialog_message` (メニューで言うところの *Messages..*)を
クローンさせるかたちで、GUIを追加する方法を示す。

---

#### 完成像
* メニュー

![メニュー](https://raw.githubusercontent.com/wiki/tgck/pd-multplay/images/gui_01.png)

* GUI

![GUI](https://raw.githubusercontent.com/wiki/tgck/pd-multplay/images/gui_02.png)

---

* ソース
[diff](https://github.com/tgck/pd-multplay/pull/3/files)


#### 手順

#####1. 処理の実体
ファイルをコピー新規で作成

	$ cp -p dialog_message.tcl dialog_message2.tcl

ネームスペース、関数名を別名にする
作成元の処理と競合を避ける程度にリネーム

	**dialog_message2.tcl**
		dialog_message -> dialog_message2
		export open_message_dialog -> export open_message_dialog2

GUIのリソースリスト更新

	**pkgIndex.tcl を更新(当該ファイルは手動更新する必要ない)**
	$ ./pkg_mkIndex.tcl	


#####2. メニュー

	**pd_menus.tcl**
	    $mymenu entryconfigure [_ "Message2..."] -command {menu_message_dialog2}
	    $mymenu add command -label [_ "Message2..."]


#####3. GUIのグローバル空間から処理実体への参照

	**pd-gui.tcl**
	    # 依存するパッケージを追加
	    package require dialog_message2


#####4. メニュー(見た目)と処理実体のバインド

	**pd_menucommands.tcl**
		proc ::pd_menucommands::menu_message_dialog2 {} {
			::dialog_message2::open_message_dialog2 $::focused_window
		}

---