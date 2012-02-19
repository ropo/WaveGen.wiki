サウンド出力のモジュール化

[[前回|SimpleWave]]の、スピーカー出力を SoundOutputDS というクラスにし、  
新しく Waveファイルを出力する SoundOutputWaveFile という出力クラスを追加

サウンドマネージャで動的に切り替えることができるように変更！

![概要](http://arc.ropo.jp/git/hub4over3.jpg)

サンプルプログラムでは [D] キーと、 [F] キーで切り替える