
# Introduction

Numba jit-decorated functions can call other functions provided that the types of these functions can be determined.

## Prerequisities

A Python function, say `foo`, can be Numba jit-compiled in three ways:
1. Using "nopython"-mode that performs type-interference to compile the function `foo` to use low-level types so that the execution of `foo` is performed directly on the low-level values (rather than on Python values that holding these). The "nopython"-mode can be used only when type-interference is possible, that is, the low-level types of all variables can be determined uniquely. The Numba jit-compiled is always faster than the corresponding pure Python program because of the eliminated Python layer but when interpreting benchmark results one needs to take into account the overheads of Numba jit-compilation, converting input Python values to low-level values, and converting the low-level returned values to Python return values.

    The "nopython"-mode compilation can be triggered using the expression
    ```
    numba.jit(foo, nopython=True).compile(<a tuple of foo argument Numba types>)
    ```
2.  Using "object"-mode that compiles the function `foo` to use CPython calls so that the execution of `foo` is performed on Python values using high-level Python operations. The "object"-mode can be used for any valid Python program. The Numba jit-compiled code is not generally faster than the corresponding pure Python program.

    The "object"-mode compilation can be triggered using the expression 
    ```
    numba.jit(foo, forceobj=True).compile(<a tuple of foo argument Numba types>)
    ```
3.  Using "default"-mode that tries "nopython"-mode first. When type-interference is unsuccessful then Numba falls back to using "object"-mode.

    The "default"-mode compilation can be triggered using the expression
    ```
    numba.jit(foo).compile(<a tuple of foo argument Numba types>)
    ```

## Calling a Python function from Numba jit-decorated functions

Consider the following example
```
def f(x):
    return x + 1

def foo(x):
    return f(x)
```
The Numba jit-compilation of `foo` in "nopython"-mode (say, using `numba.jit(foo, nopython=True).compile((numba.int32,))`) raises:
```
TypingError: Failed in nopython mode pipeline (step: nopython frontend)
Untyped global name 'f': cannot determine Numba type of <class 'function'>
```
while in "python"-mode the compilation will succeesful.

Notice that the function `f` is pure Python object that Numba (<=0.48) cannot resolve to the corresponding low-level function type and hence the failure in "nopython"-mode. However, there exists a unique low-level function type for the given use case that matches with the low-level function type of `foo` (provided that the Numba argument type `numba.int32` supports low-level addition operation with integers).

Moreover, decorating the function `f` with `numba.jit` leads to successful type-interference of `foo` without giving any additional argument type information to the Numba type-interference algorithm. This brings up a question of why Numba type-interference algorithm would not do that implicitly? Are there use cases where resolving the types of pure Python functions automatically would not be desired?
See also [callback into Python form njit'ed code](https://numba.pydata.org/numba-doc/latest/user/withobjmode.html) that illustrates the case where the argument type information can be given by other means than jit-decoration.

Next, we analyze how Numba type-interference works to fix resolving pure Python functions in "nopython"-mode. This is important for the [First-class functions support PR 4967](https://github.com/numba/numba/pull/4967).

### Compilation of a jit-decorated function

A jit-decorated function is a `Dispatcher` class instance with the following data:
* `.py_func` attribute holding the pure Python function being jit-decorated,
* `.overloads` attribute holding a mapping of signature argument types and compilation results,
* `._compiler` attribute holding a `_FunctionCompiler` instance.
(The actual implementation of `Dispatcher` class is technically more involved as it is inherited from a CPython extension type that implements a fast signature matching algorithm in C).

Numba jit-compilation is realized by the call
```
Dispatcher.compile(<Numba argument types or Signature instance>) -> <compilation result>.entry_point
```
that implements the following algorithm:
1. Set `args = tuple(<Numba argument types>)`, `return_type = <None or function Numba return type>`
2. If `args` in `Dispatcher.overloads`, return the result.
3. Otherwise compute `cres = Dispatcher._compiler.compile(args, return_type)`, store it in `Dispatcher.overloads`, and return the result.

