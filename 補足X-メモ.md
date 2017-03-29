###  動画ID　と　thread_id

  *  ユーザー動画 sm番号 getthumbinfo可 getflv可  
 動画：getflvから、 コメント：getflvからthread_id  

  *  コミュニティ動画 thread_id getthumbinfo不可 getflv可  
　動画：getflvから、 コメント：getflvからthread_id  　thumbinfoはsm番号を逆引き

  *  「動画通報」リンク(watchページ内) 逆引き用　
  *  違反動画の通報ページ allegation/sm番号　(要login)

  *  マイメモリ　コミュニティ動画と同じ

  *  チャネル動画 so番号 getthumbinfo可 getflv不可  
　301 でLocationから thread_idへリダイレクト

  *  チャネル動画 thread_id getthumbinfo可 getflv可  
　動画：getflvから、 コメント：getflvからthread_id  

  *  getthumbinfo 未ログイン状態でアクセス可能  
 ext.nicovideo.jp/api/getthumbinfo/

  *  getflv ログイン後にアクセス可能  


###  新エンコード(dmcサーバ)について

  *  ニコニコインフォ(8/26追記)  
　http://blog.nicovideo.jp/niconews/ni062609.html

  *  ニコニコ動画まとめwiki ＃エンコード設定(8/23)  
　http://nicowiki.com/encode.html#d6da8a29

  *  rigayaの日記兼メモ帳 ニコ動の新しい動画エンコード方式について (終) (8/30)  
 http://rigaya34589.blog135.fc2.com/blog-entry-828.html

  *  2ch ニコニコ動画本スレッド Part731>>327(8/20)  
　http://potato.2ch.net/test/read.cgi/streaming/1471492784/327  
      (参考　旧鯖の100MB越えPart732>>100(8/26)  
　http://potato.2ch.net/test/read.cgi/streaming/1472054120/100)

  *  ZenzaWatch (両方のサーバを選択視聴可能)HTML5版ニコニコ動画プレイヤーGreasemonkeyスクリプト  
　https://greasyfork.org/ja/scripts/14391-zenzawatch (最新8/28 随時更新)

  *  nicoddd(プレミアム会員専用のニコニコ動画専用ブラウザ) も dmc対応（8/30 以後随時更新）  
http://air.fem.jp/nicoddd/

  *  ニコ動に5分の動画を1.5GBで投稿すると80MB以下に再圧縮される（9/10まとめ)  
　http://oppai.tank.jp/n1/

  *  強制再エンコード - ニコ百(ニコニコ大百科) http://dic.nicovideo.jp/id/5439193  
「アップロード後の動画ビットレート確認」方法説明有り

  *  追記：新エンコード適用にもかかわらず旧サーバsmileのエコノミー回避仕様で投稿した場合は  
smileの方がdmcよりファイルサイズが小さいにも関わらず解像度が大きく画質も良い場合があるようです。  
smileエコノミービットレート ＜ dmc低画質ビットレート だがdmc解像度強制縮小+再エンコードのため。  
それ以外の100MB未満投稿では普通smileの方がファイルサイズが大きくなります。