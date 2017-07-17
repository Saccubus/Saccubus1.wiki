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

####    さきゅばす1.x系
_2chスレッド(http://anago.2ch.net/test/read.cgi/software/1235626069/) の３４１氏の 1.22r3 を元に、_  
_NicoBrowser拡張1.4.4および いんきゅばす1.7.2（作者：雪羽氏）の一部機能を借用して改造しました。_  
_また、ニコニコランキングメーカーnicorankから機能を借用しました。_  
_本ソフトはナンバリングだけは正式名称になったけれど実態は改造版です。_  

### リンク
* バグ報告、要望希望などは [issues](https://github.com/Saccubus/Saccubus1.x/issues) または[2chスレッド](http://egg.2ch.net/test/read.cgi/software/1449586179/) へ
* 最新版ダウンロードは [LatestRelease](https://github.com/Saccubus/Saccubus1.x/releases/latest) から。（[リリース一覧](https://github.com/Saccubus/Saccubus1.x/releases)）
*  さきゅばす1.x用のFFmpegビルドメモ（個人レポジトリ）  
https://github.com/orz-/build-ffmpeg-mingw
*  [参考サイト](https://github.com/Saccubus/Saccubus1.x/wiki/%E8%A3%9C%E8%B6%B3Y-%E5%8F%82%E8%80%83%E3%81%AB%E3%81%95%E3%81%9B%E3%81%A6%E9%A0%82%E3%81%84%E3%81%9F%E3%82%B5%E3%82%A4%E3%83%88)

### [[使い方|使い方 1 一般事項]]
* [最初に必ず読んで.txt](https://github.com/Saccubus/Saccubus1.x/blob/master/document_etc/%E6%9C%80%E5%88%9D%E3%81%AB%E5%BF%85%E3%81%9A%E8%AA%AD%E3%82%93%E3%81%A7.txt)に使い方があります。

### recent_update
[最近の更新](https://github.com/Saccubus/Saccubus1.x/wiki#recent_update)←bookmark用リンク  
1.67.7.11 FFmpeg3.2以降のDLL探索パス設定修正  
1.67.7.10 _flashページアクセス用のクッキー追加。_ (niconico仕様変更2017/07/13)  
1.67.7.02u　[ffmpeg3.3.2u](https://github.com/Saccubus/ffmpeg/releases/tag/1.67.7.02u) リリース  
1.67.7.02 ファイル名にUnicodeをそのまま表示する設定  
1.67.7.01 変換中画像表示のサイズを小画面追加  
1.67.6.29 bug fix  
1.67.6.28 変換中サムネ表示  
1.67.6.27 dmc且つエコノミー且つdmc/smile両方保存時のバグ修正(#70)  
1.67.6.26 右クリックから削除時リストソートが乱れるのを修正,リストエコ表示バグ修正  
1.67.6.25-26 自動終了設定(仮),メニューバーに表示  
1.67.6.24  ActivityPane状況表示右クリックメニューアイテム削除とコピーIDを追加  
1.67.6.24  mylistGetterでも時刻表示,login失敗時ステータスのloginメッセージを消す  
1.67.6.23b  生放送TSの運営コメント秒数指定のデグレード修正  
1.67.6.23  _session Api変更対応_ (niconico仕様変更2017/06/20)

#### ffmpeg for Saccubus1.xx
　ffmpeg3.2.4　<https://github.com/Saccubus/ffmpeg/releases/tag/1.67.2.11b>  
　ffmpeg3.3.2　<https://github.com/Saccubus/ffmpeg/releases/tag/1.67.4.21>  
　ffmpeg3.3.2u <https://github.com/Saccubus/ffmpeg/releases/tag/1.67.7.02u>

#### SDL_gfx.dll Ver 2.0.25
　[Saccubus1.67.7.01](https://github.com/Saccubus/Saccubus1.x/releases) リリースページでダウンロード


#### TIPS ####

* コメント表示数を増やすには
  *  保存するコメント数を増やす  
 →[過去ログ]に日時指定して保存する。  
  a. ファイル名に日付を追加して変換時にファイル合成する。  
 → \[保存設定][コメントファイル名に日時を付加する]  
  b. 追加保存モードにする。(保存時コメントxmlにコメントが追加される)  
 → \[保存設定][追加モードで保存]
  *  表示するコメント数を増やす。  
 → \[変換設定][表示コメント数]を40より増やす。  
(１画面に同時表示するコメント数が増える)

* コメント表示数を減らすには
  *  弾幕化しないモードにする。  
→ \[変換設定][コメントオフエリア指定]をオンにして指定欄に何も入れない。
  *  表示するコメント数を減らす。  
→ \[変換設定][表示コメント数]を40より減らす。
  *  指定エリアにコメントを被せない。  
→ \[変換設定][コメントオフエリア指定]でエリアを指定する。
  *  特定のコマンド(位置やサイズや色）のコメントを非表示に  
→ \[変換設定][NGワード]で　shita や red や big などを指定

* コメントの表示を変える色々
  *  コメントの速度や表示時間を変更。　　  
→ \[変換設定][コメント速度]で@秒数 または 速度数値。
  *  コメントを半透明にしない。　　  
→ \[変換設定][全てのコメントを不透明に]で1.0指定。
  *  html5のコメント透過の機能。　　　  
→ \[変換設定][全てのコメントを不透明に]をオンにして    
　　指定欄に0.6でコメント透過弱、0.3でコメント透過強。
  *  左端近くまたは途中でコメントが消えないようにする。　　  
→ \[変換設定][表示コメント数超過]を1にする。
  *  右端で非表示にならない。　  
→ \[変換設定][コメント速度]をオンにして指定欄に何も入れない。(1.67.2.x～)
  *  動画幅でコメント衝突判定する。　　　  
→ 同上 (1.67.2.x～)
  *  ue, shita を常に手前に表示。　　  
→ \[変換設定][レ]イヤー順の変更をオンにする。(1.67.2.x～)