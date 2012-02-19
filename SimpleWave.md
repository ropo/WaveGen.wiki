記事１本目。

何はともあれ、「音源」がないと何も音が出ないので、波形ジェネレータクラス [EffectGen.cpp](https://github.com/ropo/WaveGen/blob/a39c2f212d8fcb4f891cce0064613bb904a407fb/src/EffectGen.cpp) を作る。  

このクラスは次の波形を、指定の周波数でクソ丁寧に生成する

![概要](http://arc.ropo.jp/git/hub3over.jpg)

※ 下記の図は実際の出力をループバックアナログ録音した波長

矩形波  
![矩形波](http://arc.ropo.jp/git/wave_sq.jpg)  

のこぎり波  
![のこぎり波](http://arc.ropo.jp/git/wave_saw.jpg)  

正弦波  
![正弦波](http://arc.ropo.jp/git/wave_sine.jpg)  

三角波  
![三角波](http://arc.ropo.jp/git/wave_tri.jpg)  

ノイズ  
![ノイズ](http://arc.ropo.jp/git/wave_noi.jpg)  
