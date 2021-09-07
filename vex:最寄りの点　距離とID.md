```c#

vector pv=point(0,"P", @ptnum);
i@pId=@ptnum+1;
f@dist=abs(distance2(point(0,"P",@ptnum+1),pv) );
for (int i = 0; i < @numpt-1; i++) {
    if(i!=@ptnum){
        float dist2=abs(distance2(point(0,"P",i),pv) );
        if (@dist>dist2){
            @pId=i;
            @dist=dist2;
        }
    }
}

```
なんか、無駄が多い気もするが、

```c#
vector pv=point(0,"P", @ptnum);
// の部分は
vector pv = v@P;
//と同じなので、書く必要はなくて
f@dist=abs(distance2(point(0,"P",@ptnum+1),pv) );
// ↓↓↓　で良かったかも・・・
f@dist=abs(distance2(point(0,"P",@ptnum+1),@P) );
```


以下は、オブジェクトが本体と同じだと、同じ番号が返ってきてしまう。
ので今回上手くいかなかった！
１００は最大距離の閾値
```c#
i@near_pt=nearpoint(0,@P,100);

```