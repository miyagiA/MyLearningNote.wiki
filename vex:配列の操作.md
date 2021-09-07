```c#

// int 変数名[]　= array(要素)；　とちょっと慣れろ！・・・おおむね似た書き方では通らない。 
int num[]=array(1,2,3);　

i@num2=num[2];　//想定通り３が返ってくる
i@num3=num[3]; //要素数がはみ出ても０が表示される！　エラーにならない新設設計！？

// Spreadsheet に表示される書き方の場合　　変数型[]@変数名; とこれも慣れろ！
i[]@orthogonal_point;　

//要素削除！　０は要素番号
pop(@orthogonal_point,0);

//要素追加！　
push(@orthogonal_point,0)
//要素追加！　を for でやる場合
for(int i=0;i<@numpt-1;i++){push(@orthogonal_point,i)}

```
push pop は　なんか全然慣れない感じだけど楽！　
（配列名.pop(要素ID)の方が覚えやすいんだが・・・慣れろ！）

pushはfor文でやっても問題ないが、popは配列の前要素を消すと、番号がズレて思った結果にならないので・・・
つまりこれは自分の感覚では　list であって array ではない印象だけど、自分の知識が当てにならないので気にしない！