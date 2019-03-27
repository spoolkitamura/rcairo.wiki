Nyle::Screen
============

スクリーンクラス
----------------

描画用の画面を表すクラスです。  
(Nyle::Screenは Gtk::DrawingAreaから派生したサブクラスです)

Nyle::Screen
------------

---

コンストラクタ

new(width, height, {options})
-----------

引数

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|width|スクリーンの幅||640|
|height|スクリーンの高さ||480|

&nbsp;

オプション({options})

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|bgcolor|スクリーンの背景色|「#RRGGBB」の16進形式の文字列コードまたは色を表すシンボル<br>[(Appendix3を参照)](Appendix3-Colors)|:WHITE|
|trace|スクリーンの描画軌跡属性|true &nbsp;&nbsp;&nbsp; 描画軌跡あり<br>false  &nbsp;&nbsp; 描画軌跡なし|false|

&nbsp;

使用例

~~~ruby
# デフォルトサイズ(640x480)のスクリーンを生成します。
screen = Nyle::Screen.new
~~~

~~~ruby
# 400x300のサイズのスクリーンを生成します。
screen = Nyle::Screen.new(400, 300)
~~~

~~~ruby
# 400x300のサイズで背景色が黒のスクリーンを生成します。
screen = Nyle::Screen.new(400, 300, {bgcolor: :BLACK})
~~~

~~~ruby
# 400x300のサイズで描画軌跡のあるスクリーンを生成します。
screen = Nyle::Screen.new(400, 300, {trace: true})
~~~

~~~ruby
# デフォルトサイズ(640x480)で背景色が黒く描画軌跡のあるスクリーンを生成します。
screen = Nyle::Screen.new({bgcolor: :BLACK, trace: true})
~~~

---

インスタンスメソッド

show_all({options})
---------------

フレーム(Nyle::Frame)を生成してスクリーンを表示します。

オプション

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|title|フレーム(Nyle::Frame)の表示タイトル||'Nyle'|
|interval|フレーム(Nyle::Frame)の表示タイトル|画面描画の時間間隔(ミリ秒)|15<br>([NYLE_INTERVAL](NYLE_INTERVAL)の説明も参照してください)|

&nbsp;

使用例

~~~ruby
# 'Nyle Application'というタイトルのフレーム(Nyle::Frame)を生成してスクリーンを表示します。
scree.show_all('Nyle Application')
~~~

&nbsp;

start(*args)
------------

フレーム(Nyle::Frame)を生成してスクリーンを表示します。

引数

|名前|説明|有効値|デフォルト値|
|:--|:--|:--|:--|
|*start|スクリーン(Nyle::Screen)の `show_all`に渡される任意の引数|||

&nbsp;

使用例

~~~ruby
# 'Nyle Application'というタイトルのフレーム(Nyle::Frame)を生成してスクリーンを表示します。
scree.show_all('Nyle Application')
~~~

---

抽象メソッド

下記の各メソッドは、Nyle::Screenを継承したサブクラス内で処理を実装するためのものです。

setup
-----

スクリーン(Nyle::Screen)の startメソッドから呼び出される初期設定用メソッド

draw
----

フレーム(Nyle::Frame)から定期的に呼び出される描画用メソッド

update
------

フレーム(Nyle::Frame)から定期的に呼び出される更新用メソッド

suspend
-------

フレーム(Nyle::Frame)からスクリーンが外される際に実行されるメソッド

resume
------

フレーム(Nyle::Frame)にスクリーンがセットされる際に実行されるメソッド

&nbsp;
