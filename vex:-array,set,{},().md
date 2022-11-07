# Array
## new array
  ```c#
<type>[] Array(...)
vector v[] = vector[](array( 1, {1,2,3}, 3, s, t, Cl, P, N));
float  f[] = float[](array(1, 2, s, t, length(P-L), length(N)));
  ```
## vector3 Array
  ```c#
vector a = {0,0,0};
vector b = {1,1,1};
vector c = {2,2,2};
v[]@vecs = array(a,b,c);

v[]@v=array(@N,@N,@N);
  ```

  ```c#
vector4 v = set(1.0, 2.0, 3.0, 4.0);
matrix3 m = set(1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0);

float[] nums = {1.0, 2.0, 3.0, 4.0};
vector4 v = set(nums);


  ```