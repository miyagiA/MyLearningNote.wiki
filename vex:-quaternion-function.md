# quaternion()
## vector4  quaternion(matrix3 rotations)
```C#
//まだためしてない
//quaternion()----------------------------------------------
//●vector4  quaternion(matrix3 rotations)
//vector4  quaternion(float angle, vector axis)
//vector4  quaternion(vector angleaxis)
//vector  quaterniontoeuler(vector4 orient, int order)
//----------------------------------------------------------
```
## vector  quaterniontoeuler(vector4 orient, int order)
* 比較的理解しやすい。
* order　は書式が決まっていて普通は、XFORM_XYZ　のような書き方で良さそう。
```C#
//This means the same value as "transform" node "rotation".v@rot=chv("rot");

v@rotR=radians(v@rot);

//Get a quaternion with two inputs.
//The input is the rotation value in radians and the calculation order of the axes
//vector4  eulertoquaternion(vector rotations, int order)
vector4 quat = eulertoquaternion(v@rotR,XFORM_XYZ);

//Returns the vector 2rdInput rotated by the given quaternion .
//vector4  eulertoquaternion(vector rotations, int order)
v@P=qrotate(quat,@P);

//quaternion()----------------------------------------------
//vector4  quaternion(matrix3 rotations)
//vector4  quaternion(float angle, vector axis)
//vector4  quaternion(vector angleaxis)
//●vector  quaterniontoeuler(vector4 orient, int order)
//----------------------------------------------------------
```
## vector4  quaternion(float angle, vector axis)
* 軸毎に回転させるならこの書き方は冗長だがわかりやすい。
```C#
//This means the same value as "transform" node "rotation".
v@rot=chv("rot");
v@rotR=radians(v@rot);

vector axX=set(1,0,0);
vector axY=set(0,1,0);
vector axZ={0,0,1};

//vector4  quaternion(float angle, vector axis)
vector4 quat =quaternion(radians(v@rot.x),axX);
v@P=qrotate(quat,@P);
quat =quaternion(radians(v@rot.y),axY);
v@P=qrotate(quat,@P);
quat =quaternion(radians(v@rot.z),axZ);
v@P=qrotate(quat,@P);

//quaternion()----------------------------------------------
//vector4  quaternion(matrix3 rotations)
//●vector4  quaternion(float angle, vector axis)
//vector4  quaternion(vector angleaxis)
//vector  quaterniontoeuler(vector4 orient, int order)
//----------------------------------------------------------
```
## vector4  quaternion(vector angleaxis)
* どういうルールで動いているのか、理解できなかった・・・
* 引数を一つのベクトルしかとらないので、Lookatのような動きかと思ったがそうでもない。
```C#
//This means the same value as "transform" node "rotation".
v@rot=chv("rot");
v@rotR=radians(v@rot);

//vector4  quaternion(vector angleaxis)
//★ I can not understand....2022.12.04
vector4 quat =quaternion(v@rotR);
v@P=qrotate(quat,@P);


//quaternion()----------------------------------------------
//vector4  quaternion(matrix3 rotations)
//vector4  quaternion(float angle, vector axis)
//●vector4  quaternion(vector angleaxis)
//vector  quaterniontoeuler(vector4 orient, int order)
//----------------------------------------------------------
```
