```
//----------------------------------------------------------
// Dr. Art Hanna
// Ackermann function, A(m,n), for (0 <= m <= 3), (0 <= n <= 11)
// Problem6.c
//----------------------------------------------------------
#include <stdio.h>
#include <stdlib.h>

int calls, depth, maxDepth;

//----------------------------------------------------------
int main()
//----------------------------------------------------------
{
   int A(const int m, const int n);

   for (int m = 0; m <= 3; m++)
   {
      for (int n = 0; n <= 11; n++)
      {
         int r;
         
         calls = 0;
         depth = 0; 
         maxDepth = 0;
         r = A(m, n);
         printf("A(%2d,%2d) = %10d (%10d calls, maxDepth = %10d)\n", m, n, r, calls, maxDepth);
      }
   }
   return 0;
}

//----------------------------------------------------------
int A(const int m, const int n)
//----------------------------------------------------------
{
   int r;
   
   ++calls;     // Count the call to A()
   ++depth;     // Increase current recursion depth
   if (depth > maxDepth) 
      maxDepth = depth; // Update maximum depth

   // Ackermann function rules
   if (m == 0)
      r = n + 1;                         // Base case
   else if (m > 0 && n == 0)
      r = A(m - 1, 1);                   // Recursive case 1
   else 
      r = A(m - 1, A(m, n - 1));         // Recursive case 2

   depth--; // Decrease depth after returning
   return r;
}

```

The Ackermann function grows extremely rapidly, which makes it a classic test case for recursion and stack behavior. Here's a breakdown of the code, along with an explanation of each part:

### Global Variables ###
```
int calls, depth, maxDepth;
```
These global variables serve to instrument the program:
* `calls`: Tracks the number of times the `A()` function is called.
* `depth`: Tracks the current depth of recursion at any point.
* `maxDepth`: Tracks the maximum recursion depth encountered during the execution of `A()`.

### main() Function ###
```
int main()
{
   int A(const int m, const int n);
   ...
   system("PAUSE");
   return(0);
}
```
* Purpose: The `main()` function loops over the values of m and n in the ranges `[0, 3]` for `m` and `[0, 11]` for `n`. For each pair `(m, n)`, it calls the Ackermann function `A(m, n)` and prints the result along with the number of function calls and the maximum recursion depth.
* Resetting Instrumentation: Before each call to `A()`, the `calls`, `depth`, and `maxDepth` variables are reset to 0. This ensures that each computation of `A(m, n)` starts with a fresh count of how many times the function is called and how deep the recursion goes.

### The Ackermann Function A(m, n) ###
```
int A(const int m, const int n)
{
   int r;
   ++calls;
   ++depth;
   if ( depth > maxDepth ) maxDepth = depth;
   if ( m == 0 )
      r = n + 1;
   else if ( (m > 0) && ( n == 0) )
      r = A(m-1,1);
   else
      r = A(m-1,A(m,n-1));
   depth--;
   return( r );
}
```
#### Understanding the Ackermann Function ####
The Ackermann function is defined as:
```
A(m, n) =
  { n + 1                     if m = 0
  { A(m - 1, 1)               if m > 0 and n = 0
  { A(m - 1, A(m, n - 1))     if m > 0 and n > 0
```
* Base Case `(m == 0)`: When `m` is 0, the function simply returns `n + 1`.
* Recursive Case 1 (`m > 0` and `n == 0`): The function makes a recursive call to `A(m - 1, 1)`.
* **Recursive Case 2** (`m > 0` and `n > 0`): The function makes two recursive calls: first to `A(m, n - 1)` and then another recursive call to `A(m - 1, A(m, n - 1))`.

#### Instrumentation ####
* `++calls`: This increments the `calls` variable each time the `A()` function is invoked, keeping track of the total number of function calls.
* `++depth`: This increments the `depth` variable each time a recursive call is made, tracking how deep the current recursion goes.
* `if (depth > maxDepth)`: This checks if the current recursion depth exceeds the previous maximum. If it does, `maxDepth` is updated to the current depth.
* `depth--`: After the recursive call completes, the recursion level decreases, so `depth` is decremented.

### Recursive Growth of the Ackermann Function ###
The Ackermann function grows very quickly because it is highly recursive, especially when `m` and `n` are larger. For example:
* When `A(3, 3)` is calculated, this results in 2432 calls to the function and a maximum recursion depth of 63.
The reason the recursion depth and number of calls are so large is that each level of recursion can trigger multiple additional recursive calls (especially in the `A(m - 1, A(m, n - 1))` case).

### Program Output ###
```
printf("A(%2d,%2d) = %10d (%10d calls, maxDepth = %10d)\n", m, n, r, calls, maxDepth);
```
For each m, n pair, this line prints:
* The value of `A(m, n)`.
* The number of times the `A()` function was called.
* The maximum recursion depth encountered during the computation.

## Summary of the Ackermann Function ##

**Purpose**: The Ackermann function is a well-known example of recursion that grows very fast.

**How It Works**:

* **Base Case**: If \( m = 0 \), it returns \( n + 1 \).
* **Recursive Case 1**: If \( m > 0 \) and \( n = 0 \), it calls itself with \( m - 1 \) and 1.
* **Recursive Case 2**: If both \( m \) and \( n \) are greater than 0, it makes two recursive calls: 
  - \( A(m, n - 1) \) 
  - \( A(m - 1, \text{result from } A(m, n - 1)) \)

### Tracking Function Calls:

**Global Variables**:
* `calls`: Counts how many times the function is called.
* `depth`: Tracks the current depth of recursion.
* `maxDepth`: Keeps track of the maximum recursion depth encountered.

**Output**: The program prints the results for \( A(m, n) \) along with the number of calls and the maximum recursion depth.

### Example Output
For each pair of \( (m, n) \), the output looks like:
```
A( 0, 0) =          1 (         1 calls, maxDepth =          1)
A( 1, 1) =          3 (         3 calls, maxDepth =          2)
...
