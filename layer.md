layer
=====

レイヤーの定義(作成)
--------------------

スクリーン内にレイヤーを定義(作成)し、  
ブロックとして渡された描画内容をそのレイヤーに反映させます。

layer(id) do ～ end
--------------

引数

|名前|説明|備考|省略時のデフォルト値|
|:--|:--|:--|:--|
|id|レイヤー識別子|下記データ型の任意の値<br>シンボル、文字列、数値|:_|

&nbsp;

- 複数のレイヤーを定義(作成)した場合、プログラムの記述順に下から重ね合わされます。<br>
layerの識別子(id)とスクリーン内ので重ね合わせの順序とは関係がありません。

- layerメソッドによって定義(作成)されたレイヤーには描画の軌跡が残されます。<br>軌跡を残したくない場合は、ブロック内で Nyle.clearを実行してください。

&nbsp;

使用例

~~~ruby
Nyle.layer do
  Nyle.draw_line(40, 40, 200, 200)
end
~~~

~~~ruby
Nyle.layer(:L1) do
  Nyle.draw_circle(100, 100, 40, {color: :YELLOW})
end
Nyle.layer(:L2) do
  Nyle.draw_circle(140, 140, 40, {color: :BLUE})
end
Nyle.draw_line(60, 60, 200, 200, {weight: 10})

~~~

- 使用例として、[サンプル(random_walk_trace_layer.rb)](Samples#random_walkrb)もご参照ください。

&nbsp;
