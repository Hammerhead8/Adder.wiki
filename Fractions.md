# Introduction
This section will describe creating and using fractions. The purpose of these routines is to give the use the ability to express rational values exactly (i.e., 2/3 or 1234/56789). The data type `adder_fraction` is defined in the file `fraction.h` as
```
typedef struct
{
    long int numer;
    long int denom;
} adder_fraction;
```
This allows the system to keep track of the numerator and denominator separately. This is similar to how GMP manages fractions.

# Functions
## IO, Getters, and Setters
```adder_fraction * newFraction (long int numer, long int denom)```

This creates a new fraction with numerator and denominator supplied by the user. On success it will return a pointer to the new fraction instance, and on failure will return a NULL pointer.

```void deleteFraction (adder_fraction *f)```

This deletes the fraction pointed to by 'f'. It returns nothing.

```void printFraction (adder_fraction *f)```

This prints the exact representation of the value. The output will be of the form `numer / denom`.

`void setNumerator (adder_fraction *f, long int numerator)`

This set the value of the denominator of 'f' to the new value 'numerator'.

`void setDenominator (adder_fraction *f, long int denominator)`

This set the value of the denominator of 'f' to the new value 'denominator'.

`long int getNumerator (adder_fraction *f)`

This returns the value of the numerator of 'f'.

`long int getDenominator (adder_fraction *f)`

This returns the value of the denominator of 'f'.

`double getDecimal (adder_fraction *f)`

This returns the floating point approximation of 'f'.

## Arithmetic
`void addFractions (adder_fraction *sum, adder_fraction *f1, adder_fraction *f2)`

This takes two fractions 'f1' and 'f2' and calculates their sum. This is done the same way it would be done by hand:  find the lowest common denominator and then adding the numerators with the new denominator. The result is stored in 'sum' and a pointer to the result is returned.

`void subFractions (adder_fraction *diff, adder_fraction *f1, adder_fraction *f2)`

This works the same way as `addFractions`, but subtracts 'f1' and 'f2'. That is, it finds the value of `f1 - f2`, stores the difference in 'diff', and returns a pointer to 'diff'.

`void multFractions (adder_fraction *prod, adder_fraction *f1, adder_fraction *f2)`

This performs fraction multiplication to find the product of `f1 * f2`. This is again done the same way it would be done by hand:  multiply across the numerators and the denominators. The product is stored in 'prod' and a pointer to 'prod' is returned.

`void divFractions (adder_fraction *quot, adder_fraction *f1, adder_fraction *f2)`

This performs fraction division to find the quotient of `f1 / f2`. This is done using the "keep-change-flip" method that is taught in school. The method works by multiplying 'f1' by the reciprocal of 'f2'. In other words:  `f1 / f2 = f1 * 1 / f2`. The quotient is stored in 'quot' and a pointer to 'quot' is returned.

`void fractionInvert (adder_fraction *f)`

This takes the reciprocal of 'f'.

`void fractionPower (adder_fraction *f, double exponent)`

This raises the fraction 'f' to the given exponent. The result is found by raising the numerator and denominator separately.

## Other Functions
`void simplify (adder_fraction *f)`

This simplifies 'f' to its lowest form. This is done by finding the greatest common divisor of the numerator and denominator and dividing both the the GCD. The GCD is found by using the Euclidean Algorithm.

`long int calcGCD (long int a, long int b)`

This is not called directly by the user but instead is called by `simplify`. It implements the Euclidean Algorithm for calculating the GCD when simplifying fractions.

# Example
A simple example program is shown below. It takes two fractions, '2/3' and '123/457' and finds their sum.
```
#include "fractions.h"

int
main ()
{
    adder_fraction *a;
    adder_fraction *b;
    adder_fraction *res;

    a = newFraction (2, 3);
    if (a == NULL) {
        return -1;
    }

    b = newFraction (123, 457);
    if (b == NULL) {
        deleteFraction (a);
        return -1;
    }

    res = newFraction (1, 1);
    if (res == NULL) {
        deleteFraction (a);
        deleteFraction (b);
        return -1;
    }

    addFractions (res, a, b);
    printFraction (res);

    deleteFraction (a);
    deleteFraction (b);
    deleteFraction (res);

    return 0;
}
```
This should print '1283/1371' as the result.