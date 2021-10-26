## add point primitives center

新規ポイントと元のプリミティブのサブアトリビュートを揃えたい場合は、
元のプリミティブを削除し、アトリビュートの仕込みをした後で次のノードでマージする方が容易い。
```c#
//--- add point primitives center --- 
int cntP=addpoint(0,@P);
//--- remove input primitives ---
removeprim(0,@primnum,1);
```
