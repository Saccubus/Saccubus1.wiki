### 現状のさきゅばす1.xx用ffmpegの(GPU)HW支援はこんな感じです(Jenkinsビルドffmpeg 2016/07/04)
HW支援なので使えるHWの条件がそれぞれあります（未詳）  
CPU側の演算器などは自動的に使用されるはず(ffmpegの--enable-runtime-cpudetectで)

- DXVA2(*1)　Windows DirectXのHWアクセラレーション  
　メインオプションに -hwaccel dxva2

- NVENC(*2)　NVIDIA のグラフィックスのHW支援  
　出力オプションの -vcodec部分を変更　-vcodec h264_nvenc

- Intel QSV(*3) 　Intel CPUチップセットまたはCPUチップ内蔵GPU(HD グラフィックス等）のHW支援  
　出力オプションの -vcodec部分を変更　-c:v h264_qsv -look_ahead 0

 *1 _-threads 0 では "Hardware accelerated decoding with frame threading is known to be unstable and its use is discouraged."という警告が出るので使わないほうがいいか？_  
　_こちらの環境でも画像にノイズが出る場合がある（hwaccelのせいかどうかは不確実）_  
  wikiのテスト用コマンドは -threads 1 がある  
   `ffmpeg -hwaccel dxva2 -threads 1 -i INPUT -f null - -benchmark`  

 *2 _こちらの環境では(下の動作確認では大丈夫だったが)オプションによっては画像崩壊(1とは別現象)する。適切なオプションがまだわからない_

 *3 _内蔵GPUがデバイスマネージャで見えなかったのでマザーボードのBIOSでiGPU MultiMoniterを有効にする必要があった_  
  _こちらの環境ではNVIDIAグラフィックス(非Optimus)と内蔵GPUを両方オンにしてvcodecを変更するだけで使用できた(切り替えられた)_
  

### sm9を512x384コメント付きエンコード比較  
Windows10 64bit core-i7 6700k (skylake)  
HW用の専用オプションは未使用  
変換時間(オプションが適当なので動作確認以上の意味はありません)  
デフォルト 　2分04秒246ミリ  
DXVA2　1分55秒901ミリ  
NVENC　1分41秒232ミリ  
Intel QSV　1分51秒596ミリ

### 参照サイト
- Jenkinsビルドさきゅばす1.xx用ffmpeg [ffmpeg_1.x_20160704_050323](http://ci.ledyba.org/job/SaccubusFFmpegBuild_1.x/542/)

- [ffmpegのHW支援wiki(英語)](https://trac.ffmpeg.org/wiki/HWAccelIntro)

- [QSVEncC 導入・使用方法について rigayaの日記兼メモ帳](http://rigaya34589.blog135.fc2.com/blog-entry-704.html)

- [QSVEnc 2.53(AviUtlプラグイン) rigayaの日記兼メモ帳](http://rigaya34589.blog135.fc2.com/blog-entry-801.html)