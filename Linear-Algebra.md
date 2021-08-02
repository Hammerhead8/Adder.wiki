# Introduction
This section will describe the linear algebra routines. `matrix.h` is required to use these functions.

# Functions
## Norms
`double vectorNorm (Vector *v)`

Calculate the norm of a vector. This is equivalent to calculating the square root of the vector's magnitude. Here it is done using the cblas_dnrm2 routine.

`double matrixNorm (Matrix *M)`

Calculate the norm of a matrix. In general, this can be done by calculating `$\sqrt{trace(M' * M)}$`, since any matrix multiplied by its transpose is a square matrix. Here it is done using the LAPACKE_dlange routine.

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