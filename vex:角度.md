### 二つのベクトルの角度
```c#

vector dirn=point(0,"P",@ptnum+1)-@P;
if(@ptnum==@numpt-1){ dirn=point(0,"P",0)-@P;}
float val= dot(@N,normalize(dirn));
i@Convex=0;
if(val<0){ @Convex=1; }

vector dirf=@P-point(0,"P",@ptnum-1);
if(@ptnum==0){ dirf=@P-point(0,"P",@numpt-1);}

f@anlge=degrees(acos(dot(normalize(dirn),normalize(dirf))));**

```
```c#

//ここが肝！　内積を求めてから　acos radtodegrees　しているイメージ
f@anlge=degrees(acos(dot(normalize(dirn),normalize(dirf))));**

//SDは2Dなのでatan2(v0,v1)をディグリーにすれば大丈夫だったが、houdiniでは３次元のせいかうまくいかない。
//フリップしたりする内部的な計算が違うのかも？？
```