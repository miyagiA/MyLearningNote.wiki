### 近くのポイント

```c#
i[]@nbp=neighbours(0, @ptnum);
i[]@nrp=nearpoints(0, @ptnum,1000);
```
距離的に近くのポイント　
```c#
i[]@nrp=nearpoints(0, @ptnum,1000);
```
int [] nearpoints(<geometry>geometry, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, vector pt, float maxdist, int maxpts)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist)
int [] nearpoints(<geometry>geometry, string ptgroup, vector pt, float maxdist, int maxpts)