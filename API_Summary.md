
1. Nyleモジュール内の描画系メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|Nyle.draw_line|直線の描画||
|2|Nyle.draw_rect|矩形の描画||
|3|Nyle.draw_circle|円の描画||
|4|Nyle.draw_shape|頂点指定による図形の描画||
|5|Nyle.draw_text|文字の表示||
|6|Nyle.load_image|画像ファイルの読込み||
|7|Nyle.load_image_tiles|画像ファイルの読込み|m×n個のピースに分割|
|8|Nyle.draw_image|画像の表示||
|9|Nyle.save_image|画像ファイルへの保存||
|10|Nyle.pixel|指定座標の色情報を取得||
|11|Nyle.pixel?|指定座標の色判定||
|12|Nyle.save|現在の座標系の状態を保持||
|13|Nyle.translate|座標系の移動||
|14|Nyle.rotate|座標系の回転||
|15|Nyle.scale|座標系の拡大/縮小||

---

2. Nyleモジュール内の状態参照系メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|Nyle.mouse_x|マウスポインタのx座標を取得||
|2|Nyle.mouse_y|マウスポインタのy座標を取得||
|3|Nyle.mouse_down?|マウスボタンが押されているか||
|4|Nyle.mouse_press?|マウスボタンが押された瞬間か||
|5|Nyle.mouse_release?|マウスボタンが放された瞬間か||
|6|Nyle.key_down?|キーが押されているか||
|7|Nyle.key_press?|キーが押された瞬間か||
|8|Nyle.key_release?|キーが放された瞬間か||
|9|Nyle.mask_control?|[Ctrl]キーが押されているか||
|10|Nyle.mask_shift?|[Shift]キーが押されているか||
|11|Nyle.screen_width|表示中のスクリーンの幅を取得||
|12|Nyle.screen_height|表示中のスクリーンの高さを取得||

---

3. Nyleモジュール内のその他メソッド  

|No|Methods|Description|Notes|
|:--:|:--|:--|:--|
|1|Nyle.cr|CairoContextの取得||
|2|Nyle.quit|プログラムの終了||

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

