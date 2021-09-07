### orientalongcurve　
に平面を繋いでXAxis　を　N　に
このノードは進行方向に向かう軸をとる場合は　Tangent を　N　したりと便利！

### polyframe　
も似ているが内部的な計算がちがうっぽく、orientalongcurve　の方が扱いやすいかも？

### XZ　pointwrangle　で　normal反転
```c#
v@N*=(-1,0,-1);

```
