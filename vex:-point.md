```c#
int point=chi("point_num");
vector point_pos=point(0,"P",point);
vector other_pos=chv("other_pos");
//ポイントを含んだプリミティブのリストを返します。
i[]@prims_of_point=pointprims(0,@ptnum);
//ジオメトリの一番近いポイントの番号を返します。(option = group, maxdist)
i@nearpoint=nearpoint(0,other_pos);
//入力またはジオメトリ内のポイントの数を返します。
i@npoints=npoints(0);
//ジオメトリから最近接ポイントすべてを検索します。
float maxdist=1.0;
i[]@nearpoints=nearpoints(0,point_pos,maxdist);

//指定したポイントに接続されているポイントの数を返します。
i@neighbour_points_count=neighbourcount(0,@ptnum);
//ポイントの隣接ポイントのポイント番号の配列を返します。
i[]@neighbour_points=neighbours(0,@ptnum);
//指定したポイントに繋がっている次のポイントのポイント番号を返します。
i@neighbour=neighbour(0,@ptnum,0);
i@neighbour=neighbour(0,@ptnum,1);
i@neighbour=neighbour(0,@ptnum,2);

//指定した端点を持つハーフエッジを検索して返します。
i@pointhedge=pointhedge(0,@ptnum,point);
//------
//i@pointhedgenext=pointhedgenext();
//---------
//ポイントを含んだプリミティブのリストを返します。
i[]@pointprims=pointprims(0,@ptnum);
//ジオメトリ内のポイントの線形頂点番号を返します。
i@pointvertex=pointvertex(0,@ptnum);

//ジオメトリからPointアトリビュートの値を読み込みます。
vector pt=point(0,"P",@ptnum);
f@pt=pt.y;
s@str=itoa(pt.y*10);

//ジオメトリからポイントを削除します。
removepoint(0,3);

i@id_point=idtopoint(0,@ptnum);

//i@nametopoint=nametopoint(0,@P);
//----------------------------------
/*addpoint
addpointattrib
haspointattrib

inpointgroup
nametopoint
ndcdepth

npointsgroup
planepointdistance

pointattrib
pointattribsize
pointattribtype
pointattribtypeinfo
pointvertices
primpoint
primpoints
ptransform

setpointattrib
setpointgroup
setvertexpoint
vertexpoint
*/
```