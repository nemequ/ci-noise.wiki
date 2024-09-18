# `HEDLEY_ARRAY_PARAM(n)`

## Description

This macro is used to implement “conformant array parameters”. See
[CERT's C Coding Standard
API05-C](https://www.securecoding.cert.org/confluence/display/c/API05-C.+Use+conformant+array+parameters)
for a thorough description, but the basic idea is that it provides a way
to associate a length parameter with an array parameter.

Note that you can only reference parameters which come before the array;
in the example, if the `n` and `elems` parameters were reversed this
would likely result in an error.

Note that conformant array parameters may trigger a warning on some
compilers due to them thinking it is a VLA. The question of whether they
really are VLAs is
[ambiguous](https://stackoverflow.com/questions/49962479/are-conformant-array-parameters-vlas),
but they suffer from none of the drawbacks of variable length arrays as
array function parameters are demoted to a plain pointer. For a way to
generate an error when you use a VLA without having the compiler emit a
diagnostic for conformant array parameters, see
[`HEDLEY_REQUIRE_CONSTEXPR()`](HEDLEY_REQUIRE_CONSTEXPR.md)

## Example

```c
void print_array(int x, int y, char* elems[HEDLEY_ARRAY_PARAM(x * y)]);
```

## Implementations

There are a few exceptions for certain compilers, but For C99+ unless
`__STDC_NO_VLA__` is defined we generally prefer:

```c
#define HEDLEY_ARRAY_PARAM(n) (n)
```

Fallback:

```c
#define HEDLEY_ARRAY_PARAM(n)
```
