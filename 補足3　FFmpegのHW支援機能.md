### 現状のさきゅばす1.xx用ffmpegの(GPU)HW支援はこんな感じです([saccubus1.65.7.1](https://github.com/Saccubus/Saccubus1.x/releases/tag/1.65.7.1) ffmpeg80914d 2016/07/07)
HW支援なので使えるHWの条件がそれぞれあります  

- DXVA2(*1)　Windows DirectXのHWアクセラレーション  
　メインオプションに -hwaccel dxva2 (使用非推奨)

- NVENC(*2)　NVIDIA のグラフィックスのHW支援  
　出力オプションの `-vcodec libx264 -pix_fmt yuv420p` を  
　`-vcodec h264_nvenc -pix_fmt nv12` に変更  
使用可能なNVIDIA グラフィックボードは  
　https://developer.nvidia.com/nvidia-video-codec-sdk#gpulist  
　を見て下さい。

- Intel QSV(*3) 　Intel CPU内蔵GPUのHW支援  
　出力オプションの `-vcodec libx264 -pix_fmt yuv420p` を  
　`-vcodec h264_qsv -look_ahead 0` に変更  
　Intel CPUで使用可能なものは以下でCPUの型番を検索して  
 クイックシンクビデオ(Quick Sync Video)の項目を確認して下さい。  
 http://ark.intel.com/ja#@Processors


***


 *1 __-threads 1を入力オプションに入れれば出力をフレームスレッディングしても問題ないらしい(検証中)__  
>>-threads 0 では  
`"Hardware accelerated decoding with frame threading is known to be unstable and its use is discouraged."`  
という警告が出るので使わないほうが良い。（-threads 1でもffmpegを複数同時に実行するとダメ）

_NVENC, QSVは threading機能無しだが -threads を指定してもffmpeg複数起動しても不具合はないようだ_
  

 *2 _オプション -pix_fmt yuv420p を指定すると画面下半分の色が変になる。 nv12なら問題なさそう_

 *3 _内蔵GPUを使うにはマザーボードのBIOSで`iGPU MultiMoniter`を有効にする必要がある_  
 
  

### 1380964938(sm9マイメモ)を512x384コメント付きエンコード比較  
Windows10 64bit core-i7 6700k (skylake) NVIDIA GTX TITANX  
配布オプション　PC_640x384アス比共通による 
変換時間	
　libx264　　　1分55秒　　66MB  
　NVENC　　　1分40秒　　60MB  
　QSV　　　　1分36秒　　62MB  

### ユーザー生放送タイムシフト(30分)を640x360(入力音声サイズ)でコメント付きエンコード比較
　　　　　変換時間　変換後サイズ　変換中使用率  
libx264　　3分36秒　82MB　　CPU70%  
NVENC　　3分48秒　314MB(＊4)　CPU20%-GTX50%  
QSV　　　3分45秒　293MB(＊4)　CPU20%-GTX0%-iGPU??%  
*4 -crfオプションがうまく効いてない可能性


### 参考サイト
- Jenkinsビルドさきゅばす1.xx用ffmpeg [ffmpeg_1.x_20160704_050323](http://ci.ledyba.org/job/SaccubusFFmpegBuild_1.x/542/)

- [ffmpegのHW支援wiki(英語)](https://trac.ffmpeg.org/wiki/HWAccelIntro)

- [QSVEncC 導入・使用方法について rigayaの日記兼メモ帳](http://rigaya34589.blog135.fc2.com/blog-entry-704.html)

- [QSVEnc 2.53(AviUtlプラグイン) rigayaの日記兼メモ帳](http://rigaya34589.blog135.fc2.com/blog-entry-801.html)