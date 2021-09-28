### 近くのポイント

```c#
i[]@nbp=neighbours(0, @ptnum);
```
距離的に近くのポイント　
```c#
i[]@nrp=nearpoints(0, v@P,1000);
i[]@nrp2=nearpoints(0, set(-2400,0,300),1000);
// int型配列のアトリビュート"nrp"を作り、距離が近いポイントを登録する。
//引数は、geometry（selfなら　0　でよい。）
//v@P　としたので各ポイントの座標、別の座標なら多分、set(0,1,0)のように書く
//最後に距離をfloatで。

int [] nearpoints(<geometry>geometry, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, vector pt, float maxdist, int maxpts)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist, int maxpts)

// int型配列のアトリビュート"nrp"を作り、距離が近いポイントを登録する。
//引数は、geometry（selfなら　0　でよい。）
//v@P　としたので各ポイントの座標、別の座標なら多分、set(0,1,0)のように書く
//最後に距離をfloatで。

int [] nearpoints(<geometry>geometry, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, vector pt, float maxdist, int maxpts)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist, int maxpts)
```

