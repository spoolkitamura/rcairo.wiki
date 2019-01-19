NYLE_INTERVAL
=============

画面描画の時間間隔
------------------

画面描画の時間間隔を調整するための環境変数です。

- 設定値は10～60の間で指定してください。
- 環境変数 NYLE_INTERVALが未設定の場合、時間間隔は15(ms)が適用されます。
- 環境などによって画面描画の時間間隔が不安定になる場合があるため、<br>値を調整できるように環境変数を設けました。

&nbsp;

設定例

~~~bash
export NYLE_INTERVAL=20	# bash (MacOS X / Linux)
~~~

~~~cmd
SET NYLE_INTERVAL=20	# cmd (Windows)
~~~

~~~PowerShell
$env:NYLE_INTERVAL=20	# PowerShell (Windows)
~~~

&nbsp;
