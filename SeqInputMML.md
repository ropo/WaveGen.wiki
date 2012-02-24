MML(MusicMacroLanguage)から音を鳴らす

## MML構文
解析に大文字小文字の区別はない

* t\<num> ... テンポ
 * １分間の四分音符数を指定(BPM)。初期値 t128
* c d e f g a b ... 音階
 * 順にc=ド d=レ e=ミ f=ファ g=ソ a=ラ b=シ
 * 続いて + をつければシャープ。 - をつければフラット。 c+ でド＃  e-でミ♭。 c- も可だけど c-- や c+- 等は不可
 * さらに続いて数字を書けば音長。4なら四分音符。 4. なら付点四分音符。 .. や ... などの複付点音符も対応  
   音長指定がない場合は、l で指定した音長が使われる。c. など音長数字を省略した付点にも対応
* r ... 休符
 * 音長指定は音階指定と同じ
* l\<num> ... 基本の音長指定
 * l4 なら以後の音長省略時に四分音符長が使われる。付点対応。初期値は l4
* o\<num> ... オクターブ指定
 * o3 なら以後の音階がオクターブ 3 になる。初期値は o5
* v\<num>
 * num = ボリューム。0 は無音 127 が等倍 。それ以上はピークを超える場合があるので注意
* q\<num> ... 発音の長さを指定
 * 以後の音階の発音の割合を num = 0-100 で指定する  
   q75 を指定し四分音符を発音すると、付点８分音符長発音し１６分音符長休符となる。q75c4 は q100c8.r16 と同義
* > ... オクターブを１つ下げる
 * 以後の音階のオクターブを１つ下げる
* < ... オクターブを１つ上げる
 * 以後の音階のオクターブを１つ上げる
* @\<num> ... 音色指定
 * @0 ... 矩形波（初期値）
 * @1 ... 三角波
 * @2 ... のこぎり波
 * @3 ... 正弦波
 * @4 ... ノイズ波
* @w\<num> ... デューティー比指定
 * 音色が矩形波の場合にのみ有効
 * num = 矩形のデューティー比をパーミルで指定する (1-999)。初期値 500。　250で25%。 125で12.5%となる。
 * サンプルは [[デューティー比|Duty]]ページにて。
* [\<num> : ] ... ループ制御
 * 対になった [ ] ブロック間を、省略可能の num 回繰り返す
 * : は省略可能で最後のループ時に、ループを抜ける。 [3 ab : cd ] ef の場合は ab cd ab cd ab ef と演奏される
 * num = ループ回数。省略時は 2 で、2以上を指定
* ` " ... 一時的なオクターブ調整
 * \` は直後の音符を１オクターブ上げる。 `c は >c< と同じ
 * " は直後の音符を１オクターブ下げる。 "c は <c> と同じ
* & ... タイ、スラー接続符
 * c & c のように同じ音階をつなげると繋げた音の長さで１つの発音を行う（タイ）
 * c & e のように異なる音階をつなげると、繋げた音の長さで指定した音階をスムーズに変異する（スラー）
 * 例  
   c4&c.&c16 のようにいくらでも接続可能  
   c& [cd] のようにループなどのブロック制御にもつながる。この場合は c&cdcd と解釈される  
   サンプル音は [[スイープ|Sweep]]ページにて。
* ADSR(\<aPower>, \<aTime>, \<dTime>, \<sPower>, \<rTime>)
 * ADSRのパラメータ指定。以降の発音はこのADSRエフェクトが掛かる。パラメータはすべて少数可能
 * aPower = アタックの強さ。基本ボリュームの倍率になる
 * aTime = アタック時間 (秒)
 * dTime = ディケイ時間 (秒)
 * sPower = サスティンの強さ。基本ボリュームの倍率になる
 * rTime = リリース時間
* TRACK(\<num>)
 * num = トラック番号 0-15

## サンプル MML
 t160 o3 l8 q70 @0
 c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< <
 a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< b->b-< b->b-< b->b-< b->b-<  >
 c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< c>c< <
 a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< a->a-< b->b-< b->b-< b->b-< b->b-<  >

* 上記の音楽データ [mp3](http://arc.ropo.jp/git/hub6sample.mp3)
* 上記に ADSR(1.0, 0.01, 0.05, 0.8, 0.3) を加えた [mp3](http://arc.ropo.jp/git/hub8sample.mp3)

## サンプル
* [MML](https://raw.github.com/ropo/WaveGen/131b2fa6699e482c7a496f26aaafb82df83ed2aa/sample.mml) ... ちるの2ch - [mp3](http://arc.ropo.jp/git/hub9sample.mp3)
* [MML](https://github.com/ropo/WaveGen/blob/e7724b8be809bb0d42493594490f2237ba79fd55/sample.mml) ... ちるの3ch - [mp3](http://arc.ropo.jp/git/hub10sample2.mp3)
* [MML](https://github.com/ropo/WaveGen/blob/03c84238acbefa0647c9ab54df86a3e309578bbd/sample.mml) ... らぶそん - [mp3](http://arc.ropo.jp/git/hub12sample.mp3)
* [MML](https://github.com/ropo/WaveGen/blob/5946d2729a62656ae7da79cd209070e888a4d873/sample.mml) ... らぶそん デューティ比指定 - [mp3](http://arc.ropo.jp/git/hub13sample.mp3)