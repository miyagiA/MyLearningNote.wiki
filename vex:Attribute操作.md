### カレントポイント以外のアトリビュートのセットを試みたが、とりあえず通ったが正しく動いているか不明？
```c#
//int  setpointattrib(int geohandle, string name, int point_num, <type>value, string mode="set")

// setGiometry=self, setAttrib=@N="N"  , pointID=j, mode=add
setpointattrib(0, "N", j, @N, "add");

//what is mode better ?? 
```