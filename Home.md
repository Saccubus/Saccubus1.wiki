# さきゅばす1.x　Wiki　へようこそ！
**【ニコニコ】コメント付動画作成ツールさきゅばす1系のリポジトリです。**  
　1系改造版 1.x系 1.xx系 1.x改造版 は全て同じ意味・同じレポジトリです。  
　NicoBrowser拡張1.4.4 いんきゅばすv1 [いんきゅばすv2](https://ja.osdn.net/projects/coroid/wiki/Inqubus)は別レポジトリです。  
　1系 1.x系 は公式の旧バージョンも含みます。語が統一されていません。

###  [公式Webページ](http://saccubus.osdn.jp/) 
` さきゅばす は、ニコニコ動画の動画を、コメント付きの動画 として保存するソフトです。`  
` 画面キャプチャソフトなどでは高いスペックのコンピュータが必要で、フレームレートも低くなりがちです。`  
` しかしこのソフトウェアでは低いスペックのコンピュータでもコマ落ちすることなく、スムーズに変換する事ができます。`  
` 変換にはffmpegを用いており、iPodやPSP向けの動画を作成することも可能です。`

ニコニコ動画([niconico](http://www.nicovideo.jp/)の動画サービス)用のツールです。  
niconicoの他のサービス・コンテンツには対応していません。  
但し、ニコ生のタイムシフト録画されたflvとxmlがあれば  
「[ローカル変換](https://github.com/Saccubus/Saccubus1.x/wiki/%E8%A3%9C%E8%B6%B31-%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E5%A4%89%E6%8F%9B)」でコメント付き動画に出来ます。

####   **さきゅばす1.x系**
_2chスレッド(http://anago.2ch.net/test/read.cgi/software/1235626069/) の３４１氏の 1.22r3 を元に、_  
_NicoBrowser拡張1.4.4および いんきゅばす1.7.2（作者：雪羽氏）の一部機能を借用して改造しました。_  
_また、ニコニコランキングメーカーnicorankから機能を借用しました。_  
_本ソフトはナンバリングだけは正式名称になったけれど実態は改造版です。_

### リンク
* バグ報告、要望希望などは [issues](https://github.com/Saccubus/Saccubus1.x/issues) または [2chスレッド](http://potato.2ch.net/test/read.cgi/software/1449586179/) へ
* 最新版ダウンロードは [LatestRelease](https://github.com/Saccubus/Saccubus1.x/releases/latest) から。（[リリース一覧](https://github.com/Saccubus/Saccubus1.x/releases)）
*  さきゅばす1.x用のFFmpegビルドメモ（個人レポジトリ）  
https://github.com/orz-/build-ffmpeg-mingw   
*  [参考サイト](https://github.com/Saccubus/Saccubus1.x/wiki/%E8%A3%9C%E8%B6%B3Y-%E5%8F%82%E8%80%83%E3%81%AB%E3%81%95%E3%81%9B%E3%81%A6%E9%A0%82%E3%81%84%E3%81%9F%E3%82%B5%E3%82%A4%E3%83%88)

### [[使い方|使い方 1 一般事項]]
* [最初に必ず読んで.txt](https://github.com/Saccubus/Saccubus1.x/blob/master/document_etc/%E6%9C%80%E5%88%9D%E3%81%AB%E5%BF%85%E3%81%9A%E8%AA%AD%E3%82%93%E3%81%A7.txt)に使い方があります。

### recent_update  
[最近の更新](https://github.com/Saccubus/Saccubus1.x/wiki#recent_update)←bookmark用リンク  
1.67.1.24 -vfフィルターに@でvhextの位置を指定,@=倍率でコメントの時間を倍率制御する。  
1.67.1.23 複数行,運営コメ簡易変更後にNG適用する。  
1.67.1.22 managerInfoの表示不具合修正  
1.67.1.21 errmarkをデフォルトで消す。追加モードに-errmark=1で表示  
1.67.1.20 複数行の場合の影描画の処理高速化 (issue #49), 影描画(途中で変換が止まる)バグ修正  
1.67.1.19 Stopwatch変更(timerスレッド化)  
1.67.1.18 waybackkeyとuserkeyの競合バグ修正   
1.67.1.17 追加モードバグ修正, 過去ログ日時自動設定追加   
1.67.1.16 新Saccubus2風影を修正→saccubus2風影v2に名前変更   
1.67.1.15 html5のオプショナルスレッド取得修正とコメントJSON取得追加   
1.67.1.14 flashのオプショナルスレッド取得修正   
1.67.1.14 投稿者フィルターバグ変更   
1.67.1.13 行送りマイナス値の時の挙動修正   
1.67.1.13 ローカルプロクシ対応。  
1.67.1.12　コメント行送り量指定(issue #39)  
1.67.1.10　コメントオフエリア指定追加(issue #37)  
1.67.1.08　ニコスコメントの保存＋@ボタンで@置換の組み合わせ対応  
1.67.1.07　状況表示に動画の連番とタイトルを追加  
1.67.1.06　デバッグモードOnOffをファイルメニューに追加  
1.67.1.05　%TAGn%マクロのn=2以降の追加(issue #41)  
1.67.1.01　コメント速度指定に@秒数追加
