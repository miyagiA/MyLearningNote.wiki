```c#
float Threshold=chf("Threshold");
//Get the vector with the points before and after
v@vA=normalize(point(0, "P", @ptnum)-point(0, "P", @ptnum-1));
v@vB=normalize(point(0, "P", @ptnum)-point(0, "P", @ptnum+1));
//for start ansd ens Point
if (@ptnum==0){v@vA=normalize(point(0, "P", @ptnum)-point(0, "P", @numpt-1));}
else if (@ptnum==@numpt-1){v@vB=normalize(point(0, "P", @ptnum)-point(0, "P", 0));}
//Absolute value of vector difference
v@vC=abs(@vA+@vB);
//Erase vertices when the difference is small
if (@vC.x<Threshold && @vC.y<Threshold && @vC.z<Threshold){removepoint(0, @ptnum);}
```
```c#
i[]@connected_pts=neighbours(0, @ptnum);
```
を使えばもっとよかった！

Facet SOP
「Remove Inline Points」をチェック。
でも消せるんだけど、少し余計な点が残るので自作した。