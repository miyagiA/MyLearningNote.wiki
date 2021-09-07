### orientalongcurve　
に平面を繋いでXAxis　を　N　に
このノードは進行方向に向かう軸をとる場合は　Tangent を　N　したりと便利！

### polyframe　
も似ているが内部的な計算がちがうっぽく、orientalongcurve　の方が扱いやすいかも？

### XZ　pointwrangle　で　normal反転
```c#
v@N*=(-1,0,-1);

```

### 反転していない前提で、凹凸判定して　@Convex に出力　１＝凸　０＝凹
```c#

vector dir=point(0,"P",@ptnum+1)-@P;
if(@ptnum==@numpt){ dir=point(0,"P",0)-@P;}
float val= dot(@N,normalize(dir));
i@Convex=0;
if(@val<0){i@Convex=1;}

```