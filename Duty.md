矩形波にて、ON と OFF の比率を調整することで音質を変える

``EffectGen::ChangeSquareDuty``にて比率を指定する。

> ※ただし波形タイプが**矩形波**に限る

* ![Duty=50%](http://arc.ropo.jp/git/hub13duty50.jpg)
* ![Duty=25%](http://arc.ropo.jp/git/hub13duty25.jpg)
* ![Duty=75%](http://arc.ropo.jp/git/hub13duty75.jpg)

MML では、``@w<num>`` で１０００分率にて指定する。  
上記の図だと上から順に、``@w500`` ``@w250`` ``@w750``

> [サンプルMP3](http://arc.ropo.jp/git/hub13dutysample.mp3)  
> 同じ音階を順番に 50% 25% 12.5% 
