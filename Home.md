Windows と VisualC++ で音を作るところから遊ぶ盆栽プロジェクト

コンパイル済み実行ファイルはコミットに含まれています。  
どうやら GitHub ブラウザ上では過去バイナリは取れないぽいので最新版へのリンクのみ。  
古いのはgitで取得してください

[WaveGen.exe](https://github.com/ropo/WaveGen/blob/master/Release/WaveGen.exe?raw=true)

--------------------
盆栽済み＆予定  
説明後の Hash は、初めて実装したコミット。不具合があって直後に修正されている場合もある。

1. [[単純な波形|SimpleWave]] ... Hash : [a39c2f2...](https://github.com/ropo/WaveGen/commit/a39c2f212d8fcb4f891cce0064613bb904a407fb) 2012/2/17
 * 波を作ろう
2. [[出力をスピーカー以外に対応|SoundOutputModule]] ... Hash : [6d8577b...](https://github.com/ropo/WaveGen/commit/6d8577bba367eedecd75fdc5c07305b547dd42c0) 2012/2/19
 * 出力先もスイッチングしたい
3. 再生するプレーヤーを作る
 * [[簡単な埋め込みで発音する|SeqInputConst]] SeqInputConst ... Hash : [e6cd873...](https://github.com/ropo/WaveGen/commit/e6cd8739a50ad98a8ac31a706fc6a55f3d0ca669) 2012/2/20
 * [[演奏データで曲を！|SeqInputMML]] SeqInputMML ... Hash : [745faf7...](https://github.com/ropo/WaveGen/commit/745faf74f2880f2bdcacc95f33b1d9e15b98dd04) 2012/2/21
4. [[同時発音数を増やす|Mixing]] ... Hash : [131b2fa...](https://github.com/ropo/WaveGen/commit/131b2fa6699e482c7a496f26aaafb82df83ed2aa) 2012/2/22
 * 単音じゃヤダ
5. エフェクターをミキサに入れる
6. ADSRエフェクトを入れる ... Hash : [4322fd3...](https://github.com/ropo/WaveGen/commit/4322fd369c2e797dd61d3f31cd4085f3bfd1c5e0) 2012/2/21
 * 音を豊かに
7. [[エコーエフェクトを入れる|EffectEcho]]
 * よく聞こえる不思議
* :
* :

--------------------
盆栽ポリシー

* サウンドフォントは使わない
* FFT ネタは主軸にしない
* UIを除くモジュールは動的ライブラリ化する
* 速度優先にせず float 使いまくる
* シーケンスエディトは MML になるかもしれない
* インポータでは .mid を扱う予定