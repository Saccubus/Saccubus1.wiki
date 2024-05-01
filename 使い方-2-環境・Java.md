### □動作環境
    Windows XP/7/8/8.1/10/11 desktop　（多分Vistaも動くはず）

**※WindowsXP/7では表示されない絵文字が多いのでWindows10/11をおすすめいたします**   

### ●対応Javaバージョン
 Javaランタイム Java8 JRE8 または JDK1.8が必要です。  
  最近アップデートしていない場合は必ず更新して下さい。  
  Java7 - JRE7 と JDK1.7はPublicUpdate終了のため非推奨。  
  JRE6 JDK1.6 JRE5 JDK1.5はテストしていません。  
  　<http://java.com/ja/>  
  からインストールして下さい。~~通常は32bit版です。  
  64bit版をダウンロードするには説明を読んで従って下さい。~~   
  **Java8 64bit版で問題ないです**   

### ◆Javaのパスの設定(参考)
　auto.batやdebug.batを実行するにはjava.exeがPathに設定されていることが必要です。  
　windows7まではsystem32にjava.exeが自動でインストールされますが  
　場合によってはされないこともあります。(またwindows8以降ではされませんでした。)  
　最近Java8ではまたJavaインストール時にPathが通るように成ったようです。  
　「java.exe は、内部コマンドまたは外部コマンド、
操作可能なプログラムまたはバッチ ファイルとして認識されていません。」  
　のエラーが出る場合Javaをパスに設定するには以下のページを参考にしてください。  
　参考：Windows 7 にパス(Path)を設定する  
　　<http://blog.cnu.jp/2009/11/06/windows-7-path/>  
　　<http://blog.cnu.jp/2010/11/10/shortcut-environment/>  
　参考：Windows8にjava7を入れてみたよ（Windows 8以降）  
　　<http://javatechnology.net/tool/windows8-java7-install/>  
　参考:Windows10で環境変数（システム環境変数、ユーザ環境変数）を追加  
　　<http://www.wannko.net/windows10/etc/kankyo.html>  
　参考:Windows 10プリインストール機初期設定の留意点(Win10環境変数エディタ)  
　　<http://pc.watch.impress.co.jp/docs/column/win10uw/20151224_736655.html>  

### ◆16:9黒枠なしの（PSPなどの）動画について
　　初期化した後の変換オプション設定（従来）ではコメントは  
　　原宿プレイヤーと同じく動画より1/30上下にはみ出していましたが、  
　　変換オプション設定（共通）でははみ出さなくなりました。  
　　コメント全体を画面内に収まるよう縮小しています。

### ●動作確認
　　Windows8/8.1/10はデスクトップUIでのIE11/Firefoxで確認しました。  
　　Windows8スタイルUIではIEとのブラウザ共有は出来ませんでした。Chromeは不可です。  
　　Windows10でEdge(Spartan)とのブラウザ共有は不可、IE11は可能です。  

### ●注意(ver1.67.3.13)
 * 本Revの人柱用レベルは前Rev.と同じくらいです。
 * 配布形態　　ffmpeg3.2.2同梱版
 * 本Rev.は確定版SDLライブラリ（2012/11/02版）を同梱しています。（binフォルダ内） 
 * optionFFAAC（FFmpegN3.1用 2017.02.11版）optionFDev（実験用 2015/03/08版）を同梱。

