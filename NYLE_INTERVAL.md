NYLE_INTERVAL
=============

画面描画の時間間隔(ミリ秒)
----------------------

画面描画の時間間隔を調整するための環境変数です。

- 設定値は 5～1000(ミリ秒)の間で指定してください。
- 環境変数 NYLE_INTERVALが設定されている場合、<br>アプリケーション内での指定値よりも優先されます。
- 環境変数 NYLE_INTERVALが設定されておらず<br>アプリケーション内でも時間間隔の指定がない場合、<br>デフォルトの時間間隔として15(ミリ秒)が適用されます。
- 環境などによって画面描画の時間間隔が不安定になる場合があるため、<br>値を調整できるように環境変数を設けました。

&nbsp;

設定例

bash (macOS / Linux)
~~~bash
$ export NYLE_INTERVAL=30
~~~

cmd (Windows)
~~~cmd
> SET NYLE_INTERVAL=30
~~~

PowerShell (Windows)
~~~PowerShell
> $env:NYLE_INTERVAL=30
~~~

&nbsp;
