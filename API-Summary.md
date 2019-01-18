
1. Nyleモジュール内の描画系メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|draw_line|直線の描画||
|2|draw_rect|矩形の描画||
|3|draw_circle|円の描画||
|4|draw_shape|頂点指定による図形の描画||
|5|draw_text|文字の表示||
|6|load_image|画像ファイルの読込み||
|7|load_image_tiles|画像ファイルの読込み|m×n個のピースに分割|
|8|draw_image|画像の表示||
|9|save_image|画像ファイルへの保存||
|10|pixel|指定座標の色情報を取得||
|11|pixel?|指定座標の色判定||
|12|translate|座標系の移動||
|13|rotate|座標系の回転||
|14|scale|座標系の拡大/縮小||
|15|save|現在の座標系の状態を保持||

---

2. Nyleモジュール内の状態参照系メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|mouse_x|マウスポインタのx座標を取得||
|2|mouse_y|マウスポインタのy座標を取得||
|3|mouse_down?|マウスボタンが押されているかどうかの判定||
|4|mouse_press?|マウスボタンが押された瞬間かどうかの判定||
|5|mouse_release?|マウスボタンが放された瞬間かどうかの判定||
|6|key_down?|キーが押されているかどうかの判定||
|7|key_press?|キーが押された瞬間かどうかの判定||
|8|key_release?|キーが放された瞬間かどうかの判定||
|9|mask_control?|[Ctrl]キーが押されているかどうかの判定||
|10|mask_shift?|[Shift]キーが押されているかどうかの判定||
|11|screen_width|スクリーンの幅を取得||
|12|screen_height|スクリーンの高さを取得||

---

3. Nyleモジュール内のその他メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|cr|CairoContextの取得||
|2|quit|プログラムの終了||

---

4. Nyleモジュール内のクラス  

|No|Classes|Description|Notes|
|:--:|:--|:--|:--|
|1|Nyle::Frame|フレームクラス|Nyle::Screen制御用|
|2|Nyle::Screen|スクリーンクラス||

---

5. Nyleモジュールから参照する環境変数  

|No|Variables|Description|Notes|
|:--:|:--|:--|:--|
|1|NYLE_INTERVAL|画面描画の時間間隔|5～100 (milli seconds)||

