行列の計算は順番によって結果が異なる
移動、回転、スケールの順だと、ワールド中心で回転スケールがなされる。
一方、スケール、回転、移動の順だと、オブジェクトの中心でスケールと回転が行われたものが移動する。
回転、スケールの順だと、四角形の場合歪むが、スケール、回転の順だと形は歪まない。

トランスフォーム・マトリクスの計算

1. まず単位行列をつくる
5. それらに必要な要素、移動量とか回転量とか軸とか拡大率とかの変数を準備
3. 必要なマトリクス系関数にて、単位行列を加工
4. ＠Pにマトリクスを乗算

終わり
※マトリクスは単位行列を何度もマトリクス系関数で加工して、
　最後に頂点座標などに乗算する。
　一つのマトリクスでも十分複雑なデータに感じるが、
　何度もマトリクス同士の乗算をして最終的なマトリクスを求める。
※ということは、逆行列があると、変形前に戻せるのだから、
　スクリーン座標からワールド座標に戻したりが簡単なのかも？

## matrix2*2
```c#
matrix2 mat=set(1,2,3,4);
2@mat=mat;
```
## matrix3*3
```c#
matrix3 mat=set(1,2,3,4,5,6,7,8,9);
3@mat=mat;
```
## matrix4*4
```c#
matrix mat=set(1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16);
4@mat=mat;
```
## matrix4_new_style
```c#
matrix mat1=set(1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16);
matrix mat2={1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16};
matrix mat3={{1,2,3,4},{5,6,7,8},{9,10,11,12},{13,14,15,16}};
matrix mat4=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
//matrix mat5={set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16)};
matrix mat5=set({1,2,3,4},{5,6,7,8},{9,10,11,12},{13,14,15,16});
4@mat1=mat1;
4@mat2=mat2;
4@mat3=mat3;
4@mat4=mat4;
4@mat5=mat5;
```
## matrix4_ident
```c#
//マトリクスの初期化　単位行列をつくる！
matrix mat=ident();
4@mat=mat;
```
## determinant
```c#
//determinant　が0なら逆行列はないので、単位行列に戻せない・・・という実験、その１

matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
float det= determinant(mat);
f@det=det;// display 0 ⇒ 逆行列がない

matrix mat2=set(set(3,1,3,4),set(1,5,2,6),set(4,6,2,6),set(2,6,8,3));
float det2= determinant(mat2);
f@det2=det2;// display 482 ⇒ 逆行列があるので、単位行列に戻せる
```
## inverse
```c#
//determinant　が0なら逆行列はない場合
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
float det= determinant(mat);
f@det=det;//det = 0 なので逆行列はない

matrix imat=invert(mat);//あえて逆行列を作って
matrix cmat=mat*imat;//行列*逆行列＝単位行列　になるはずだが・・・
4@cmat=cmat;//　det = 0 だったため、単位行列に戻らない。しかしエラーもでない。　invert(mat)が使えない値をだしているだけ。
//つまり　determinant(mat)　のチェックをしないでinvert(mat)をやっていると、問題を見落とす可能性がある。

//逆行列がある場合
matrix mat2=set(set(3,1,3,4),set(1,5,2,6),set(4,6,2,6),set(2,6,8,3));
float det2= determinant(mat2);
f@det2=det2;//　det != 0 なので、逆行列はあるはず

matrix imat2=invert(mat2);
matrix cmat2=mat2*imat2;
4@cmat2=cmat2; //e-07,e-08 は誤差があるがほぼ0 e-07が意味するのは　”その手前の数”ｘ（10-7乗）つまりｘ0.0000001
//故に cmat2 は 単位行列とみて良い
```
## transpose_matrix_rows_and_columns
```c#
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
4@mat=mat;
//transpose matrix rows and columns 
4@tmat=transpose(mat);
```
## multiplication_with_scaler
```c#
//matrix * scaler (float)
//全ての要素にスカラーを乗算するだけ。シンプル。
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));

mat*=chf("num");
4@mat=mat;
```
## multiplication_with_idencity_matrix
```c#
//matrix * scaler (float)
//全ての要素にスカラーを乗算するだけ。シンプル。
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));

mat*=chf("num");
4@mat=mat;

//matrix * matrix
//[a,b].[e,f]=[A,B]  =[ A=ae+bg, B=af+bh ] 
//[c,d] [g,h] [C,D]   [ C=ce+dg, D=cf+dh ]

matrix mat1=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
matrix mat2=set(set(16,15,14,13),set(12,11,10,9),set(8,7,6,5),set(4,3,2,1));
matrix mat3 = mat1*mat2;
matrix mat4 = mat2*mat1;
4@mat3=mat3;//かける順番が異なるため、結果が異なるが、同じマトリクスを乗算しているため対称性がある。
4@mat4=mat4;
mat2=ident();
4@imat=mat2;
matrix mat5 = mat1*mat2;
matrix mat6 = mat2*mat1;
4@mat5=mat5;//かける順番が異なるが、単位行列をかけた場合は同じになる。
4@mat6=mat6;
```
## multiplication_with_transpose_matrix
```c#
//matrix * matrix
//[a,b].[e,f]=[A,B]  =[ A=ae+bg, B=af+bh ] 
//[c,d] [g,h] [C,D]   [ C=ce+dg, D=cf+dh ]

//マトリクスの乗算は、一般的な数字と異なり、掛ける順番で答えが変わる。要素の並びが逆になる。

matrix mat1=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));
matrix mat2=set(set(16,15,14,13),set(12,11,10,9),set(8,7,6,5),set(4,3,2,1));

matrix mat3 = transpose(mat1)*transpose(mat2);
matrix mat4 = transpose(mat2*mat1);// (mat1*mat2)ではない！ 
//値は同じになる。　マトリクスを置換した後に乗算するのと、乗算した後に置換するのでは、掛け算する順番が逆になる。
4@mat3=mat3;
4@mat4=mat4;

//掛け算の順を逆にした場合
matrix mat5 = transpose(mat2)*transpose(mat1);//　２、１の順で乗算
matrix mat6 = transpose(mat1*mat2);//１，２の順で乗算
4@mat5=mat5;
4@mat6=mat6;
```
## multiplication_with_vector
```c#
// vector*matrix  
//           [a,b,c]
// [x,y,z] * [d,e,f]
//           [g,h,i]
vector v=set(1,2,3);
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));

vector v1=v*mat;
vector v2=mat*v;
//　vector*matrix　は順序を変えても同じ結果になる。
v@v1=v1;
v@v2=v2;
```
## translation_calculation_order
```c#
// vector*matrix  
//translate matrix 
//             [1,0,0,0]
// [x,y,z,1] * [0,1,0,0] = [x+a,y+b,z+c,1]
//             [0,0,1,0]
//             [a,b,c,1]
// x calc.... x*1+y*0+z*0+1*a=x+a
vector v=set(1,2,3);
matrix mat=set(set(1,2,3,4),set(5,6,7,8),set(9,10,11,12),set(13,14,15,16));

vector v1=v*mat;
vector v2=mat*v;
//　vector*matrix　は順序を変えても同じ結果になる。
v@v1=v1;
v@v2=v2;
```
## translation
```c#
// vector*matrix  
//translate(matrix mat,vector move);

//             [1,0,0,0]
// [x,y,z,1] * [0,1,0,0] = [x+a,y+b,z+c,1]
//             [0,0,1,0]
//             [a,b,c,1]
// x calc.... x*1+y*0+z*0+1*a=x+a

vector move= chv("move");

matrix mat=ident();
translate(mat,move);
@P*=mat;
//@P=@P+mat; // "vector + matrix" error!! must use multiply.
```
## scaling
```c#
// vector*matrix  
//scale matrix 
//             [a,0,0,0]
// [x,y,z,1] * [0,b,0,0] = [ax,by,cz,1]
//             [0,0,c,0]
//             [0,0,0,1]
// x calc.... x*a+y*0+z*0+1*0=ax
vector scale= chv("scale");

matrix mat=ident();
scale(mat,scale);
@P*=mat;
//@P=@P+mat; // "vector + matrix" error!! must use multiply.
```
## translate3type_localRotation
```c#
matrix mat=ident();

float ang=radians(chf("angle"));
vector axis=set(0,1,0);
vector move=set(chf("move"),0,0);
vector scale=set(chf("scale"),1,1);

scale(mat,scale);
rotate(mat,ang,axis);
translate(mat,move);

@P*=mat;
```
## rotation_per_axis
```c#
// vector*matrix  
//rotation matrix 

//             X axsis rotation      Y axsis rotation     Z axsis rotation 
//---------------------------------------------------------------------------------
//             [1 ,0    ,0     ,0]   [cosB  ,0 ,sinB ,0]   [cosY  ,-sinY ,0 ,0]
// [x,y,z,1] * [0 ,cosA ,-sinA ,0] * [0     ,1 ,0    ,0] * [sinY  ,cosY  ,0 ,0]
//             [0 ,sinA ,cosA  ,0]   [-sinB ,0 ,cosB ,0]   [0     ,0     ,1 ,0]
//             [0 ,0    ,0     ,1]   [0     ,0 ,0    ,1]   [0     ,0     ,0 ,1]
//---------------------------------------------------------------------------------


matrix mat=ident();

vector ang=radians(chv("angle"));
vector axisX=set(1,0,0);
vector axisY=set(0,1,0);
vector axisZ=set(0,0,1);
rotate(mat,ang.x,axisX);
rotate(mat,ang.y,axisY);
rotate(mat,ang.z,axisZ);
@P*=mat;

//@P=@P+mat; // "vector + matrix" error!! must use multiply.
```
## translate3type_woldRotation
```c#
matrix mat=ident();

float ang=radians(chf("angle"));
vector axis=set(0,1,0);
vector move=set(chf("move"),0,0);
vector scale=set(chf("scale"),1,1);

translate(mat,move);
scale(mat,scale);
rotate(mat,ang,axis);

@P*=mat;
```
## rotation_axis_by_other_line
```c#
// vector*matrix  
//rotation matrix 

//             X axsis rotation      Y axsis rotation     Z axsis rotation 
//---------------------------------------------------------------------------------
//             [1 ,0    ,0     ,0]   [cosB  ,0 ,sinB ,0]   [cosY  ,-sinY ,0 ,0]
// [x,y,z,1] * [0 ,cosA ,-sinA ,0] * [0     ,1 ,0    ,0] * [sinY  ,cosY  ,0 ,0]
//             [0 ,sinA ,cosA  ,0]   [-sinB ,0 ,cosB ,0]   [0     ,0     ,1 ,0]
//             [0 ,0    ,0     ,1]   [0     ,0 ,0    ,1]   [0     ,0     ,0 ,1]
//---------------------------------------------------------------------------------

vector axis=point(1,"P",1);
float ang=radians(chf("angle"));

matrix mat=ident();
rotate(mat,ang,axis);
@P*=mat;
//@P=@P+mat; // "vector + matrix" error!! must use multiply.
```
```c#

```
```c#

```