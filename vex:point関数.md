# ポイント
## 近くのポイント 
### 隣接ポイントの番号　
```c#
i[]@nbp=neighbours(0, @ptnum);
//ptnumとエッジを共有しているすべてのポイントの番号
//このポイント番号の順番は特に意味はない
```
### 隣接ポイントの数　
```c#
i@nbcount=neighbourcount(0,@ptnum);
//ptnumとエッジを共有しているすべてのポイントの数
```

### 距離的に最も近いポイント　
```c#
i@nrpt=nearpoint(1, v@P);
//Wrangleの入力１番目のオブジェクトの各ポイントに最も近い、（同様にWranngleの）入力０番目オブジェクトのポイントの番号。

//以下バリエーション。グループ指定も可能なようだ
int  nearpoint(<geometry>geometry, vector pt)
int  nearpoint(<geometry>geometry, vector pt, float maxdist)
int  nearpoint(<geometry>geometry, string ptgroup, vector pt)
int  nearpoint(<geometry>geometry, string ptgroup, vector pt, float maxdist)
```
### 距離的に近くのポイント　（オブジェクトがselfの場合、値は自分のポイントも含む）
```c#
i[]@nrp=nearpoints(0, v@P,1000);
i[]@nrp2=nearpoints(0, set(-2400,0,300),1000);
// int型配列のアトリビュート"nrp"を作り、距離が近いポイントを登録する。
//引数は、geometry（selfなら　0　でよい。）
//v@P　としたので各ポイントの座標、別の座標なら多分、set(0,1,0)のように書く
//最後に距離をfloatで。

i[]@nrp=nearpoints(0, v@P,10000,2);
//ポイント最大数も指定できる　ここでは２個　
//ちなみにオブジェクトがselfの場合、値は自分のポイントも含めて返してくるので、maxptが１だと@ptnum　の値しか返ってこない

//以下バリエーション。グループ指定も可能なようだ
int [] nearpoints(<geometry>geometry, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, vector pt, float maxdist, int maxpts)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist, int maxpts)

```

