# attrib move poitn to vertex 

## Houdini export Alenbic(ABC) vertexColorRGBA

already pointattrib have v@Cd ando f@Alpha

vertexwrangle 
```c#
vector cd3 =pointattrib(0,"Cd",@ptnum,1);
float f =pointattrib(0,"Alpha",@ptnum,1);

p@Cd = set(cd3.r, cd3.g, cd3.b, f);
```