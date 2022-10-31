```c#
//プリミティブに含まれるポイントIDの配列を取得
i[]@pts=primpoints(0,@primnum);
for(int i=0;i<len(@pts);i++)
{
    //setpointattrib(0,"ConvexEdge",@pts[i],"0","set");
    //setpointattrib(0,"ConcaveEdge",@pts[i],"0","set");
    //setpointattrib(0,"FlatEdge",@pts[i],"0","set");
}

//ハーフエッジを含んだプリミティブを取得　ハーフエッジ14番のプリミティブ番号を取得
//i@prim = hedge_prim(0,14);

// primsID from PointId
i[]@t0=pointprims(0,@pts[0]);
i[]@t1=pointprims(0,@pts[1]);
i[]@t2=pointprims(0,@pts[2]);

// Select primitives on both sides of an edge
int len0=len(i[]@t0);
int len1=len(i[]@t1);
int len2=len(i[]@t2);
i[]@f0;
for(int i=0;i<len0;i++)
{
   for(int j=0;j<len1;j++)
   {
        if(@t0[i]==@t1[j])
        {
          append(@f0,@t0[i]);
          break;
        }
   }
   if(len(@f0)==2){break;}
}

i[]@f1;
for(int i=0;i<len1;i++)
{
   for(int j=0;j<len2;j++)
   {
        if(@t1[i]==@t2[j])
        {
          append(@f1,@t1[i]);
          break;
        }
   }
   if(len(@f1)==2){break;}
}

i[]@f2;
for(int i=0;i<len0;i++)
{
   for(int j=0;j<len2;j++)
   {
        if(@t0[i]==@t2[j])
        {
          append(@f2,@t0[i]);
          break;
        }
   }
   if(len(@f2)==2){break;}
}



// get dot and acos
if(len(@f0)==2)
{
    vector n0=prim(0,"N",@f0[0]);
    vector n1=prim(0,"N",@f0[1]);
    f@d0=dot(n0,n1);
    f@acos0=degrees(acos(@d0));
    
    int p0[]=primpoints(0,@f0[0]);
    int p1[]=primpoints(0,@f0[1]);
    vector c0=(point(0,"P",p0[0])+point(0,"P",p0[1])+point(0,"P",p0[2]))/set(3,3,3);
    vector c1=(point(0,"P",p1[0])+point(0,"P",p1[1])+point(0,"P",p1[2]))/set(3,3,3);
    float dotC=dot(n0,normalize(c1-c0));
    if(dotC < chf("ConvexThres"))
    {
        setpointattrib(0,"ConvexP",@pts[0],1,"set");
        setpointattrib(0,"ConvexP",@pts[1],1,"set");
        setedgegroup(0,"ConvexEdge",@pts[0],@pts[1],1);
    }
    else if(dotC > chf("ConcaveThres"))
    {
        setpointattrib(0,"ConcaveP",@pts[0],1,"set");
        setpointattrib(0,"ConcaveP",@pts[1],1,"set");
        setedgegroup(0,"ConcaveEdge",@pts[0],@pts[1],1);
    }
    else
    {
        setpointattrib(0,"FlatP",@pts[0],1,"set");
        setpointattrib(0,"FlatP",@pts[1],1,"set");
        setedgegroup(0,"FlatEdge",@pts[0],@pts[1],1);
    } 
}
if(len(@f1)==2)
{
    vector n0=prim(0,"N",@f1[0]);
    vector n1=prim(0,"N",@f1[1]);
    f@d1=dot(n0,n1);
    f@acos1=degrees(acos(@d1));
    
    int p0[]=primpoints(0,@f1[0]);
    int p1[]=primpoints(0,@f1[1]);
    vector c0=(point(0,"P",p0[0])+point(0,"P",p0[1])+point(0,"P",p0[2]))/set(3,3,3);
    vector c1=(point(0,"P",p1[0])+point(0,"P",p1[1])+point(0,"P",p1[2]))/set(3,3,3);
    float dotC=dot(n0,normalize(c1-c0));
    if(dotC < chf("ConvexThres"))
    {
        setpointattrib(0,"ConvexP",@pts[1],1,"set");
        setpointattrib(0,"ConvexP",@pts[2],1,"set");
        setedgegroup(0,"ConvexEdge",@pts[1],@pts[2],1);
    }
    else if(dotC > chf("ConcaveThres"))
    {
        setpointattrib(0,"ConcaveP",@pts[1],1,"set");
        setpointattrib(0,"ConcaveP",@pts[2],1,"set");
        setedgegroup(0,"ConcaveEdge",@pts[1],@pts[2],1);
    }
    else
    {
        setpointattrib(0,"FlatP",@pts[1],1,"set");
        setpointattrib(0,"FlatP",@pts[2],1,"set");
        setedgegroup(0,"FlatEdge",@pts[1],@pts[2],1);
    } 
}
if(len(@f2)==2)
{
    vector n0=prim(0,"N",@f2[0]);
    vector n1=prim(0,"N",@f2[1]);
    f@d2=dot(n0,n1);
    f@acos2=degrees(acos(@d2));
    
    int p0[]=primpoints(0,@f2[0]);
    int p1[]=primpoints(0,@f2[1]);
    vector c0=(point(0,"P",p0[0])+point(0,"P",p0[1])+point(0,"P",p0[2]))/set(3,3,3);
    vector c1=(point(0,"P",p1[0])+point(0,"P",p1[1])+point(0,"P",p1[2]))/set(3,3,3);
    float dotC=dot(n0,normalize(c1-c0));
    if(dotC < chf("ConvexThres"))
    {
        setpointattrib(0,"ConvexP",@pts[0],1,"set");
        setpointattrib(0,"ConvexP",@pts[2],1,"set");
        setedgegroup(0,"ConvexEdge",@pts[0],@pts[2],1);
    }
    else if(dotC > chf("ConcaveThres"))
    {
        setpointattrib(0,"ConcaveP",@pts[0],1,"set");
        setpointattrib(0,"ConcaveP",@pts[2],1,"set");
        setedgegroup(0,"ConcaveEdge",@pts[0],@pts[2],1);
    }
    else
    {
        setpointattrib(0,"FlatP",@pts[0],1,"set");
        setpointattrib(0,"FlatP",@pts[2],1,"set");
        setedgegroup(0,"FlatEdge",@pts[0],@pts[2],1);
    } 
}
```