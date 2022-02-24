# attrib move poitn to vertex 

## Houdini export Alenbic(ABC) vertexColorRGBA

already pointattrib have v@Cd ando f@Alpha

vertexwrangle 
```c#
vector cd3 =pointattrib(0,"Cd",@ptnum,1);
float f =pointattrib(0,"Alpha",@ptnum,1);

p@Cd = set(cd3.r, cd3.g, cd3.b, f);
```

# attrib move prim to point 

基本的に移動先タイプのwrangleを利用する（のだと思う）。
pointwrangle 
```c#
//　引数は、ジオメトリ名＝セルフの場合は0で良い。　
//　ついで、ストリング型のプロパティ、出力側タイプのナンバー、４つ目の使い方は理解できていない。
float y = primattrib(0,"copynum",@primnum,1);
//　↑あまり違いが分かっていないが、最後に引数で１か０を入れる。
//　↓もしくは、下の書き方だと、引数は三つで良い。
float y = prim(0,"copynum",@primnum);

v@cPos=set(0,y,0);
```