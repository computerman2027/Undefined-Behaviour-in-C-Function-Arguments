# Undefined Behavior in C: Multiple Modifications in Function Arguments

## Overview

This project demonstrates **undefined behavior in C** when the same
variable is **modified multiple times within a single function call**.

Example program:

``` c
#include<stdio.h>

int i = 0;

int main()
{
    printf("%d %d %d %d\n", i, i++, ++i, i++);
    return 0;
}
```

This program was compiled using:

-   GCC
-   Clang

Both compilers produced **different outputs**, even though the source
code is identical.

------------------------------------------------------------------------

## Observed Outputs

### GCC

    3 2 2 0

### Clang

    0 0 2 2

------------------------------------------------------------------------

## Why This Happens

### Important Rule in C

The C language **does NOT define the order of evaluation of function
arguments.**

When the same variable is:

-   Read (`i`)
-   Modified (`i++`, `++i`)

inside a single function call, the **execution order is not defined by
the C standard.**

Example:

``` c
printf("%d %d %d %d\n", i, i++, ++i, i++);
```

Here:

-   `i` is accessed
-   `i` is incremented multiple times

There is **no defined sequence** between these operations.

Because of this, the program has **undefined behavior**.

------------------------------------------------------------------------

## Undefined Behavior

Undefined behavior means:

-   Different compilers may produce different outputs
-   The same compiler may produce different outputs with optimization
-   The program may behave unpredictably

This is why:

-   GCC produced one result
-   Clang produced another result

If the behavior was defined by the C language standard, then the output
would be the **same across all compilers.**

Since it is **not defined**, the compiler decides how to evaluate the
expression.

------------------------------------------------------------------------

## Important Concept

C allows writing this code:

``` c
printf("%d %d %d %d\n", i, i++, ++i, i++);
```

There is **no compilation error.**

However:

-   The behavior depends on the compiler
-   The order of execution depends on the compiler implementation

Because of this, this type of code is considered:

-   Bad practice
-   Unsafe
-   Non-portable

It should be avoided.

This kind of code is often referred to as **illegal or unsafe C code**,
even though it compiles successfully.

------------------------------------------------------------------------

## Correct Way

Always separate modifications into different statements.

Example:

``` c
#include<stdio.h>

int i = 0;

int main()
{
    int a = i;
    int b = i++;
    int c = ++i;
    int d = i++;

    printf("%d %d %d %d\n", a, b, c, d);
    return 0;
}
```

This produces predictable output.

------------------------------------------------------------------------

## Assembly Explanation

The difference in output happens because **GCC and Clang generate
different assembly code.**

### Clang Assembly Behavior

Relevant section from `clang.s`:

    movl i(%rip), %esi
    movl i(%rip), %edx
    addl $1, %eax
    movl %eax, i(%rip)

    movl i(%rip), %ecx
    addl $1, %ecx
    movl %ecx, i(%rip)

    movl i(%rip), %r8d
    addl $1, %eax
    movl %eax, i(%rip)

Execution order approximately:

1.  `i` → 0
2.  `i++` → 0 (i becomes 1)
3.  `++i` → 2
4.  `i++` → 2 (i becomes 3)

Result:

    0 0 2 2

------------------------------------------------------------------------

### GCC Assembly Behavior

Relevant section from `gcc.s`:

    movl i(%rip), %edx
    leal 1(%rdx), %eax
    movl %eax, i(%rip)

    movl i(%rip), %eax
    addl $1, %eax
    movl %eax, i(%rip)

    movl i(%rip), %ecx

    movl i(%rip), %eax
    leal 1(%rax), %esi
    movl %esi, i(%rip)

    movl i(%rip), %esi
    movl %edx, %r8d
    movl %eax, %edx

Execution order approximately:

1.  `i++` → i=1
2.  `++i` → i=2
3.  `i++` → i=3
4.  `i` evaluated last → 3
5.  Original value used for last argument → 0

Result:

    3 2 2 0

------------------------------------------------------------------------

## Key Takeaway

**C does not define the order of execution of function arguments.**

If the same variable is modified multiple times inside a single
expression:

    printf("%d %d %d %d\n", i, i++, ++i, i++);

then:

-   The result depends on the compiler
-   The program becomes non-portable
-   Behavior is undefined

Therefore:

**This type of code should always be avoided.**

------------------------------------------------------------------------

## Files in This Project

    unsafe_Modification.c            -> Source code
    gcc.s                            -> GCC generated assembly
    clang.s                          -> Clang generated assembly
    unsafe_Modification_gcc.out      -> GCC executable
    unsafe_Modification_clang.out    -> Clang executable

------------------------------------------------------------------------

## Conclusion

Even though the code compiles successfully, the behavior is **not
guaranteed by the C language standard.**

Different compilers may produce different outputs because:

-   The order of evaluation is not defined
-   The compiler chooses the execution order

For portable and reliable C programs:

**Never modify the same variable multiple times in a single
expression.**
