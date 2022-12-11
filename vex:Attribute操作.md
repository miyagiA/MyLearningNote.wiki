### カレントポイント以外のアトリビュートのセットを試みたが・・・
とりあえず通ったが正しく動いているか不明？
```c#
//int  setpointattrib(int geohandle, string name, int point_num, <type>value, string mode="set")

// setGiometry=self, setAttrib=@N="N"  , pointID=j, mode=add
setpointattrib(0, "N", j, @N, "add");

//what is mode better ?? 
```

### point処理でも、そのポイントに対応したプリミティブの情報がとれる
　（プリミティブにアトリビュートがセットしてある前提）
```c#
//i@primIDp2=primattrib(0,"primId",@primnum,1);
//Both possible up and down way
i@primIDp=prim(0,"primId",@primnum);
```
### point処理で @numpt を得ることは可能
※おそらく　@primnum は無理ちゃうかな？
```c#
for(int i=0;i<@numprim;i++)
{.....}
```
### setpointattrib　setpointgroup　@numpt=3 の場合の処理
```c#
int l0=addprim(0,"polyline",pt3,pt0);
int l1=addprim(0,"polyline",pt3,pt1);
int l2=addprim(0,"polyline",pt2,2);
int l3=addprim(0,"polyline",pt2,3);

vector tan=normalize(point(0,"P",0)-point(0,"P",1));
vector n0=prim(0,"N",0);
vector n1=prim(0,"N",1);

vector v0=cross(tan,n0);
v0*=sign(dot(v0,point(0,"P",2)-pos));
setpointattrib(0,"P",4,v0,"set");

vector v1=cross(tan,n1);
v1*=sign(dot(v1,point(0,"P",3)-pos));
setpointattrib(0,"P",5,v1,"set");

setpointattrib(0,"Cd",4,set(1,0,0),"set");
setpointattrib(0,"Cd",7,set(1,0,0),"set");
setpointattrib(0,"Cd",5,set(1,0,0),"set");
setpointattrib(0,"Cd",6,set(0,1,1),"set");
setpointgroup(0,"guide",4,1,"set");
setpointgroup(0,"guide",7,1,"set");
setpointgroup(0,"guide",5,1,"set");
setpointgroup(0,"guide",6,1,"set");
```