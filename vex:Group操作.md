### 既存のグループにアクセスして値を変える
```c#
//ポイントアトリビュート、セルフジオメトリ、group:corner,point番号に対して０をセットする
setpointgroup(0,"corner",@ptnum,0,"set");
```
### グループの新規設定も可能。※先頭は数字が使えない。
```c#
setpointgroup(0, "pt_allConvexRight", @ptnum, 1, "set");

//先頭は数字が使えない
//setpointgroup(0, "3pt_allConvexRight", @ptnum, 1, "set");
```