# Array
##  New Array
```c#
//---array types---
//required between arguments ";"
float add2num(float num1;float num2){return num1+num2;}
f@a2n=add2num(@ptnum,10.1);

// datatype + Variable name + [] ={,,,};
int ar[]={1,1,2,3,56,5};
//If you want to publish attributes, When using an array
// datatype symbol + [] + @ + Variable name [] ={,,,};
i[]@ar2=ar;

vector an_array[] = { {1, 2, 3}, {2, 3, 4}, {4, 5, 6} };
```
## Array Function
```c#
 //---array type functions---
// need function keyword,to avoid ambiguity, When using an array
function vector[] rgb_array(){return { {1, 0, 0}, {0, 2, 0}, {0, 0, 3} };}
v[]@va=rgb_array();

//int[] too, need function keyword,to avoid ambiguity, When using an array
function int[] arrayfunc(){return {11, 22, 33};}
i[]@af=arrayfunc();

function int[] for_array(int array0[];int array1[])
{
    int outArray[];
    for(int i=0;i<len(array0);i++)
    {
        for(int j=0;j<len(array1);j++)
        {
            append(outArray,array0[i]+array1[j]);
        }
    }
    return outArray;
}
int ar0[]={1,2,3};
int ar1[]={5,6,7};
i[]@arryFuncTest=for_array(ar0,ar1);
```
# String
```c#
//---String composition function---

string addString(string s0;string s1)
{
  string st=s0+s1;
  return st;//Cannot return when creating variable
}
string s0="Thunder";
string s1="Dlc"; 
//Accepts only defined variables as arguments
string @st="Houdini";
@st+=addString(s0,s1);
//Characters "Dlc " cannot be passed directly to arguments
//@st2=addString(s0,"Dlc");
```


