## Detail Attribute Wrangle
```c#
//---- uv to maya ------
s@maya_uv_mapped_uv = "uv";
s@maya_uv_name = "map1";
s@maya_uv_current = "map1";

//---- ** Cd=Vector Alpha=Float  not v@Cd !! ------
//---- vertex Alpha ------
//s@maya_colorset_mapped_Alpha = "Alpha";
//---- vertex Color ------
s@maya_colorset_mapped_Cd = "Cd";
s@maya_colorset_name = "colorSet1";
s@maya_colorset_current = "colorSet1";
```
## Primitives Attribute Wrangle
```c#
//---- normal to maya edge ------
@maya_shading_group;
```
## Verticse Attribute Wrangle
```c#
//---- normal to maya edge ------
i@maya_locked_normal = 1;

//---- soft edge ------
// ** to Maya softEdge... Normal Setting = [Vertices, 180, ByFaceArea]
//i@maya_hard_edge = 0;
```