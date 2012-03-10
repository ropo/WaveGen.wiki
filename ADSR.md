次のルールでボリュームを調整するエフェクト

1. 発音開始前を無音（ボリューム０）とし、発音開始と同時にいきなり最大音量にならずに、aTime (AttackTime)秒後に指定音量(aPower)になるように、ボリュームが増える。(A)
2. (A)地点に到達したら、dTime (DecayTime)秒後に指定音量(sPower)になるように、ボリュームが遷移する。(D)
3. 発音中なら sPower を維持する。(S)
4. 発音が終了したら、rTime (ReleaseTime)秒後に無音になるように、ボリュームが減衰する。(R)

![概要](http://arc.ropo.jp/git/hub8adsr.jpg)

※この図では波形が０～１ですが、実際はADSR線が０軸にて上下ミラーされた-１～０～+１の範囲で波形が出来ます

上記の過程でボリュームが調整される


aTime = dTime = rTime = 0 の場合は、ADSRエフェクトが無い状態になる。※aTimeとdTimeが0なので aPowerは使用されない


## サンプルMML
[↓サンプルMP3](http://arc.ropo.jp/git/hub8adsr.mp3)

    r2 l8 q50 v30 @0
    
    ADSR( 0, 0   , 0   , 1  , 0   )  cdefgab`c r2
    ADSR( 0, 0   , 0   , 1  , 0.2 )  cdefgab`c r2
    ADSR( 1, 0.05, 0.03, 0.8, 0.2 )  cdefgab`c r2
> MMLのADSRパラメータは、順に  
> aPower係数(元の音量の倍率), aTime(秒), dTime(秒), sPower(元の音量の倍率), rTime(秒)