# オブジェクトの全頂点を回転させて、ノーマルも回転させる
## 角度を一律に与える場合

1. 1.1 クーオータニオンの設定
1. vector4 q=quaternion(回転量,回転軸);
1. 2.1 回転   
1. vector v=qrotate(q,頂点座標);
1. 3.1 頂点座標に vを代入
1. 頂点座標=v

1. 2.2 ピボット毎にオフセットする場合
1. vector v=qrotate(q,頂点座標-ピボット座標);
1. 3.1 頂点座標に vを代入
1. 頂点座標=v+ピボット座標


### Z軸回転のサンプル
```c#
//--- rot value ---
float val=chf("val");

//--- to (x,y) and (-y,x) ---
float Rx= cos(val);
float Ry= sin(val);
vector2 V0=set(Rx,Ry);
vector2 V1=set(-Ry,Rx);

//--- rot poinr normal ---
vector2 Vn=set(v@N.x,v@N.y);
float Dv0= dot(Vn,V0);
float Dv1=dot(Vn,V1);

vector VDn=set(Dv0,Dv1,v@N.z);
v@N=VDn;

//--- rot  point position ---
vector2 Vp=set(v@P.x,v@P.y);
float Dp0 = dot(Vn,V0);
float Dp1 = dot(Vn,V1);
vector VDp=set(Dp0,Dp1,v@P.z);
v@P=VDp;

//　normal is vector from "point".
//  not vector from "wolrld center" or "object center".
```

### 頂点ノーマルを回転軸に沿ってクオータニオンでのPoint座標回転
```c#
//--- if offset x=2 ---
vector offs=set(2,0,0);

//--- rotation value ---
float angle=radians(@Frame);

//---set rotatin axsis ---
vector vect=v@N;

//---get quaternion ---
vector4 q=quaternion(angle,vect);

//---set vector to position ---
vector pos=v@P-offs;
vector v=qrotate(q,pos);
v@P=v;
```
### ピボットと回転軸に沿ってクオータニオンでのPoint座標回転
```c#
//--- rotation value ---
float angle=radians(@Frame);

//---set rotatin axsis ---
vector vect=set(0,0,1);

//---get quaternion ---
vector4 q=quaternion(angle,vect);

//---set rotatin pivot ---
vector pivot= set(2,0,0);

//---set vector to position ---
vector pos=v@P-pivot;
vector v=qrotate(q,pos);
v@P=v;
```
### 複数のピボットと回転軸に沿ってクオータニオンでのPoint座標回転
```c#
//--- rotation value ---
float angle=radians(@Frame);
//---set rotatin axsis ---
vector vect=set(1,0,0);
//---get quaternion ---
vector4 q=quaternion(angle,vect);

//---set rotatin pivot ---
vector pivot=v@CdCnt;
//---set vector to position ---
vector pos=v@P-pivot;
vector v=qrotate(q,pos);
//v.x=0;
v@P=v+pivot;
```