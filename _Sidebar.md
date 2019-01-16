[![][logo]](.)
* 概要
  * [はじめに]()
  * [インストール方法]()
  * [使い方]()
  * [動作環境]()
* コーディングスタイル
  * [基本的なプログラミング]()
  * [複数画面の切替え]()
  * [サンプルプログラム]()
* APIリファレンス
  * [API一覧](API-Summary)
  * 描画系メソッド
    * [[draw_line]]
    * [[draw_rect]]
    * [[draw_circle]]
    * [[draw_shape]]
    * [[draw_text]]
    * [[load_image]]
    * [[load_image_tiles]]
    * [[draw_image]]
    * [[save_image]]
    * [[pixel]]
    * [pixel?](pixel=)
    * [[save]]
    * [[translate]]
    * [[rotate]]
    * [[scale]]
  * 状態参照系系メソッド
    * [[mouse_x]]
    * [[mouse_y]]
    * [mouse_down?](mouse_down=)
    * [mouse_press?](mouse_press=)
    * [mouse_release?](mouse_release=)
    * [key_down?](key_down=)
    * [key_press?](key_press=)
    * [key_release?](key_release=)
    * [mask_control?](mask_control=)
    * [mask_shift?](mask_shift=)
    * [[screen_width]]
    * [[screen_height]]
  * その他メソッド
    * [[cr]]
    * [[quit]]
  * クラス
    * [[Nyle::Frame]]
    * [[Nyle::Screen]]
  * 環境変数
    * [[NYLE_INTERVAL]]
* 補足資料
  * [マウスボタン](A1-MouseButtons)
  * [キーコード](A2-Keycodes)
  * [カラー](A3-Colors)
* チュートリアル
  * [[Ruby Tutorial]]
  * [[Ruby Chipmunk Integration]]
  * [[C++ Tutorial]]
  * [[Basic Concepts]]
* ヒント集
  * [RDoc][rdoc]


* In-Depth Documentation
  * [RDoc][rdoc]
  * [C++ Documentation][doxygen]
  * [[Window Main Loop]]
  * [[Supported Audio Formats]]
  * [[Hacking Gosu]]
* Deployment
  * [[Ruby Packaging on OS X]]
  * [[Ruby Packaging on Windows]]
* [Gosu Boards][boards]
  * [Gosu Exchange][exchange] - Questions? Ask them here.
  * [Gosu Showcase][showcase] - Show off your projects.
  * [Extending Gosu][extending] - Libraries that play nicely with Gosu.
  * [reddit: r/gosu][reddit]

[web]: https://www.libgosu.org/
[boards]: https://www.libgosu.org/cgi-bin/mwf/forum.pl
[exchange]: https://www.libgosu.org/cgi-bin/mwf/board_show.pl?bid=3
[showcase]: https://www.libgosu.org/cgi-bin/mwf/board_show.pl?bid=2
[extending]: https://www.libgosu.org/cgi-bin/mwf/board_show.pl?bid=4
[reddit]: https://reddit.com/r/gosu
[rdoc]: http://www.rubydoc.info/github/gosu/gosu
[doxygen]: https://www.libgosu.org/cpp/
[issues]: https://github.com/gosu/gosu/issues
[logo]: images/nyle_logo.png
