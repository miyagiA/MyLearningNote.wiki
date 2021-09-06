i@pId;
float dist=1000000;
vector myV=point(0,"P", @ptnum);

for (int i = 0; i < @numpt-1; i++) {
    if(i!=@ptnum){
        float d=abs(distance2(point(0,"P",i),myV) );
        if (dist>d)
        {
            @pId=i;
            dist=d;
        }
    }
}


float threshold_y=chf( "threshold_y");
float threshold_xz=chf( "threshold_xz");
i[]@orthogonal_point;
vector pt0=point(0,"P",@ptnum);

//List vertices of the same height and at orthogonal positions
for(int i=0;i<@numpt-1;i++)
{
    if(@ptnum==0 && i==@numpt-1 || @ptnum==@numpt-1 && i==0) {continue;}
    else if(i!=@ptnum && i!=@ptnum+1 && i!=@ptnum-1)
    {
            vector pt1=point(0,"P",i);
            if (abs( pt1.y-pt0.y)<threshold_y)
            {
                 if( abs(pt1.x-pt0.x)<threshold_xz || abs(pt1.z-pt0.z)<threshold_xz)
                 {push(@orthogonal_point,i);}
            }
    }
}
i@len_pt=len(@orthogonal_point);

int num[]=array(1,2,3);
i@num2=num[2];
i@num3=num[3];

if(@len_pt>=1)
{
    int id=@orthogonal_point[0];
    // float dist= abs(pt0-point(0,"orthogonal_point",0));
    // f@ddst=dist;
    // for(int i=1;i<@len_pt-1;i++)
    // {
    //     float dist2 = abs(pt0-point(0,"orthogonal_point",i));
    //     if (dist > dist2)
    //     {
    //             dist=dist2;
    //             id=@orthogonal_point[i];
    //             pop(@orthogonal_point,0);
    //     }
    //     else
    //     {
    //         pop(@orthogonal_point,i);
    //     }
    // }
}
