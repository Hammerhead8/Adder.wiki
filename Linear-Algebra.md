# Introduction
This section will describe the linear algebra routines. `matrix.h` is required to use these functions.

# Functions
## Norms
`double vectorNorm (Vector *v)`

Calculate the norm of a vector. This is equivalent to calculating the square root of the vector's magnitude. Here it is done using the cblas_dnrm2 routine.

`double matrixNorm (Matrix *M)`

Calculate the norm of a matrix. In general, this can be done by calculating $\sqrt{trace(M' * M)}$, since any matrix multiplied by its transpose is a square matrix. Here it is done using the LAPACKE_dlange routine.

## Matrix Decompositions and Eigenvalues
`Matrix * qr (Matrix *m)`

Calculate the QR decomposition of a square matrix. This is done using the LAPACKE_dgeqr2 routine.

`Matrix * lq (Matrix *m)`

Calculate the LQ decomposition of a square matrix. This is done using the LAPACKE_dgelq2 routine.

`Matrix * lu (Matrix *m)`

Calculate the LU decomposition of a square matrix. This is done using the LAPACKE_dgetrf2 routine.

`Vector * eigenValues (Matrix *M)`

Calculate the eigenvalues of a square matrix. This is done using the LAPACKE_dgeev routine. If an error occurs or the calculation fails then the function returns NULL. Otherwise it returns a vector containing the eigenvalues.

## Other Routines
`Vector * linearSolve (Matrix *M, Vector *b)`

Solve a system of linear equations. This is done using the LAPACKE_dgesv routine. The function returns NULL if no solution exists, otherwise it returns a vector containing the solutions.

`Matrix * transpose (Matrix *m)`

Transpose the matrix. That is, swap the values in the matrix along the main diagonal. This is done by first creating a new matrix of the correct dimensions and then inputting the values to the new matrix. For example, the matrix
```
1 2 3
4 5 6
7 8 9
```
would be transposed as
```
1 4 7
2 5 8
3 6 9
```

`void vectorTranspose (Vector *v)`

Transpose the vector. This is simply done by changing a row vector to a column vector, or vice versa. Because a vector is only one dimensional, only the orientation field in the vector structure defined in `matrix.h` needs to be changed.

``Matrix * inverse (Matrix *m)`

Calculate the inverse of a matrix. This is done by first calculating the LU factorization using the LAPACKE_dgetfr routine and then finding the inverse using LAPACKE_dgetri. If either the factorization or the inverse is singular then the function returns NULL. Otherwise, it returns a pointer to the inverse.

# Examples
Suppose we have a matrix
```
1 2
3 4
5 6
```
and a vector
```
7
8
```
and we want to multiply them. We can do that using the `mvMultiply` function. A program to do this could be written as follows.
```
#include "matrix.h"

int
main ()
{
    double aValues[6] = {1, 2, 3, 4, 5, 6};
    double bValues[2] = {7, 8};
    Matrix *A;
    Vector *b;
    Vector *res;

    /* Create the A matrix using row major orientation */
    A = matrixInit (ROW_MAJOR, 3, 2, aValues);
    if (A == NULL) {
        return INIT_ERROR;
    }

    /* Create the B vector as a column vector */
    b = vectorInit (COLUMN_VECTOR, 2, bValues);
    if (b == NULL) {
        deleteMatrix (A);
        return INIT_ERROR;
    }

    /* Perform the calculation */
    res = mvMultiply (A, b);

    /* Print the result */
    printVector (res);

    deleteMatrix (A);
    deleteVector (b);
    deleteVector (res);

    return 0;
}
```
Calling this file test.c, it can be compiled using something like `gcc test.c matrix.c -o test -lcblas` and gives the following output:
```
23
53
83
```

As a more practical example, suppose we need to balance the following chemical equation:  ![equation](http://www.sciweavers.org/tex2img.php?eq=C_2%20H_2%20Cl_4&bc=Black&fc=White&im=jpg&fs=12&ff=arev&edit=0). While this can be done by hand, it can also be done using linear algebra. Using the following convention:  `x1 = C, x2 = H, x3 = Cl, x4 = Ca, x5 = O`, we can write a 5x5 matrix where the rows correspond to the elements and the column correspond to the molecules.
```
| 2 0 -2  0  0 |
| 2 2 -1  0 -2 |
| 4 0 -3 -2  0 | = M
| 0 1  0 -1  0 |
| 0 2  0  0 -1 |
```
We can then take the four leftmost columns to be A and the rightmost column to be b. This gives an overdetermined system of equations in the form `Ax = b`. This can then be solved using the odLinearSolve function.
```
#include <stddef.h> /* For NULL */
#include "matrix.h"
#include "linalg.h"

int
main ()
{
    double aValues[] = {2, 0, -2, 0, 2, 2, -1, 0, 4, 0, -3, -2, 0, 1, 0, -1, 0, 2, 0, 0};
    double bValues[] = {0, -2, 0, 0, -1};
    Matrix *A;
    Vector *b;
    Vector *res;

    /* Error checking code is omitted. Always check for NULL pointers being returned */
    A = matrixInit (ROW_MAJOR, 5, 4, aValues);
    b = vectorInit (COLUMN_VECTOR, 5, bValues);

    res = odLinearSolve (A, b);

    printVector (res);

    deleteMatrix (A);
    deleteVector (b);
    deleteVector (res);

    return 0;
}
```
This gives the following output:
```
-1.0
-0.5
-1.0
-0.5
0.0
```
Note that the last row is zero. Since this is an overdetermined system, we can assume that its value is -1. Multiplying every value by -2 gives the correct solution.