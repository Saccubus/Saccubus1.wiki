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

### 最近の更新
1.66.3.11　vhook(nicovideoE.dll)バグ修正  
1.66.3.10　メタデータ設定追加  
1.66.3.08　3.01から個別変換ボタンが効かなくなっていたバグ修正  
1.66.3.05　html5β版の視聴ページ対応(smile,dmc,threadkey,投稿者フィルター)  
1.66.3.05　optionFDev libvo_aacencをaacに変更  
1.66.2.16　表示コメント数超過時「新しいコメントを無視する」(issue #35)  
1.66.2.16　一般アカウントのdmcアクセス修正(issue #34)  
1.66.2.11　変換動画low_追加とファイル名マクロバグ修正追加  
1.66.2.8　 FFmpeg3.2.2 に更新  
1.66.2.8　 リクエスト履歴にマイリスト履歴を追加  
1.66.2.8　 dmcからのflv(avc+aac)をダウンロード後にmp4コンテナに自動変換(issue #31)  
1.66.2.8　 項目表示をパネル単位で非表示切り替え可能。アクションメニューに追加  
1.66.2.8　 economy時、変換後動画にもlow_追加　(issue#32)  
1.66.2.8　 保存変換出力ファイル名置換マクロ追加  
1.66.1.2b (ffmpeg n3.2.2更新)　（[ffmpegバイナリーzip](https://github.com/Saccubus/ffmpeg/releases/tag/1.66.1.2b)）  
1.66.1.2 　ffmpeg n3.2に更新　NVENC API 7.x対応(Pascal GTX 1060,1070,1080以降)  
1.66.1.1a　auto.bat時のログ出力, http://・・・smid?ref= 形式時のバグ修正  
1.66.1.1a　キーワード・タグ検索でタイトルの抽出修正  
1.66.1.0 　dmc(S)ダウンロード修正,既定で有効