再生時に時間管理をし、適切なタイミングで簡単な再生を行うモジュール

![概要](http://arc.ropo.jp/git/hub5over.jpg)

## SeqInputConst

１秒ごとに、ド・レ・ミ・（無音）を、EffectGen の矩形波にて再生する。

再生周波数は、SeqInputConst::GetFreq にて、オクターブ 0 の ドから、オクターブ 10 のファまで127個をテーブルとして持っている