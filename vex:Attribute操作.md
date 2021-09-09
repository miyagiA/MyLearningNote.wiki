### カレントポイント以外のアトリビュートのセットを試みたが・・・
とりあえず通ったが正しく動いているか不明？
```c#
//int  setpointattrib(int geohandle, string name, int point_num, <type>value, string mode="set")

// setGiometry=self, setAttrib=@N="N"  , pointID=j, mode=add
setpointattrib(0, "N", j, @N, "add");

//what is mode better ?? 
```

### point処理でも、そのポイントに対応したプリミティブの情報がとれる
　（プリミティブにアトリビュートがセットしてある前提）
```c#
//i@primIDp2=primattrib(0,"primId",@primnum,1);
//Both possible up and down way
i@primIDp=prim(0,"primId",@primnum);
```
### point処理で @numpt を得ることは可能
※おそらく　@primnum は無理ちゃうかな？
```c#
for(int i=0;i<@numprim;i++)
{.....}
```