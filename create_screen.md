create_screen
=============

Nyle::Screenクラスのインスタンを生成
------------------------------------

Nyle::Screenクラスのインスタンを生成します。

create_screen(*args)
--------------------

引数

|名前|説明|備考|
|:--|:--|:--|
|*args|Nyle::Screenクラスの initializeに渡される任意の引数|詳細については<br>Nyle::Screen[Nyle-Screen]の説明を参照してください|

&nbsp;

戻値

|内容|
|:--|
|Nyle::Screenクラスのインスタンス|

&nbsp;

使用例

~~~ruby
# Nyle::Screenクラスのインスタンスを生成し、screenに代入します。
# (image = Nyle::Screen.new と同じ挙動です)
image = Nyle.create_screen
~~~

&nbsp;
