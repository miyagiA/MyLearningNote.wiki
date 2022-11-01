```c#
//プリミティブに含まれるポイントIDの配列を取得
i[]@primPts=primpoints(0,@primnum);
/*for(int i=0;i<len(@primPts);i++)
{
    setpointattrib(0,"ConvexEdge",@primPts[i],"0","set");
    setpointattrib(0,"ConcaveEdge",@primPts[i],"0","set");
    setpointattrib(0,"FlatEdge",@primPts[i],"0","set");
}*/

//ハーフエッジを含んだプリミティブを取得　ハーフエッジ14番のプリミティブ番号を取得
//i@prim = hedge_prim(0,14);

// primsID from PointId
i[]@nbdFace0=pointprims(0,@primPts[0]);
i[]@nbdFace1=pointprims(0,@primPts[1]);
i[]@nbdFace2=pointprims(0,@primPts[2]);

// Select primitives on both sides of an edge
//----------
function int[] getFacesByEdgePoints(int pArray0[]; int pArray1[])
{
    int tmp[]={};
    for(int i=0;i<len(pArray0);i++)
    {
       for(int j=0;j<len(pArray1);j++)
       {
            if(pArray0[i]==pArray1[j])
            {
              append(tmp,pArray0[i]);
              break;
            }
       }
       if(len(tmp)==2){break;}
    }
    return tmp;
}
//----------

i[]@edgeFace0 = getFacesByEdgePoints(@nbdFace0, @nbdFace1);
i[]@edgeFace1 = getFacesByEdgePoints(@nbdFace1, @nbdFace2);
i[]@edgeFace2 = getFacesByEdgePoints(@nbdFace0, @nbdFace2);
//----------
void setEdgeGroupType(float dotP; float convexThres; float concaveThres; int p0;int p1)
{    
    if(dotP < convexThres)
    {
        //setpointattrib(0,"ConvexP",p0,1,"set");
        //setpointattrib(0,"ConvexP",p1,1,"set");
        setedgegroup(0,"ConvexEdge",p0,p1,1);
    }
    else if(dotP > concaveThres)
    {
        //setpointattrib(0,"ConcaveP",p0,1,"set");
        //setpointattrib(0,"ConcaveP",p1,1,"set");
        setedgegroup(0,"ConcaveEdge",p0,p1,1);
    }
    else
    {
        //setpointattrib(0,"FlatP",p0,1,"set");
        //setpointattrib(0,"FlatP",p1,1,"set");
        setedgegroup(0,"FlatEdge",p0,p1,1);
    } 
}
float getDot(int f0; int f1)
{
    vector n0=prim(0,"N",f0);
    int p0[]=primpoints(0,f0);
    int p1[]=primpoints(0,f1);
    vector c0=(point(0,"P",p0[0])+point(0,"P",p0[1])+point(0,"P",p0[2]))/set(3,3,3);
    vector c1=(point(0,"P",p1[0])+point(0,"P",p1[1])+point(0,"P",p1[2]))/set(3,3,3);
    float dotC=dot(n0,normalize(c1-c0));
    return dotC;
}
//----------
float ConvexThres=chf("ConvexThres");
float ConcaveThres=chf("ConcaveThres");
//----------
// get dot and acos
if(len(@edgeFace0)==2)
{
    float dotCenters= getDot(@edgeFace0[0],@edgeFace0[1]);  
    setEdgeGroupType(dotCenters,ConvexThres,ConcaveThres,@primPts[0],@primPts[1]);   
}
else if(len(@edgeFace0)!=2){setedgegroup(0,"BorderEdge",@primPts[0],@primPts[1],1);}
if(len(@edgeFace1)==2)
{
    float dotCenters= getDot(@edgeFace1[0],@edgeFace1[1]); 
    setEdgeGroupType(dotCenters,ConvexThres,ConcaveThres,@primPts[1],@primPts[2]);  
}
else if(len(@edgeFace1)!=2 ){setedgegroup(0,"BorderEdge",@primPts[1],@primPts[2],1);}
if(len(@edgeFace2)==2)
{
    float dotCenters= getDot(@edgeFace2[0],@edgeFace2[1]);
    setEdgeGroupType(dotCenters,ConvexThres,ConcaveThres,@primPts[0],@primPts[2]);  
}
else if(len(@edgeFace2)!=2 ){setedgegroup(0,"BorderEdge",@primPts[0],@primPts[2],1);}
```