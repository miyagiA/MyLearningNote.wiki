グループには専用の関数を利用
  ```c#
int bourdary=inpointgroup(0, "boundary",@ptnum);
// int n= inpointgroup(<geometry>geometry, string groupname, int pointnum)
int n=inprimgroup(0, "boundary",@ptnum)
int n=invertexgroup(0, "boundary",@ptnum)
  ```