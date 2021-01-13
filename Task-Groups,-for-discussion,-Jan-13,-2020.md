# Task groups

## NULL support

Currently, NULL values are supported for all numeric types as well as for array columns:
```
@omnisci('int32(Column<T>, OutputColumn<T>)', T=['double', 'float', 'int64', ...])
def mycopy(x, y):
    for i in range(len(x)):
        if x.is_null(i):
            y.set_null(i)
        else:
            y[i] = x[i]
    return len(x)
```
WIP: `x.is_null()` where `x` is `Array<T>` or `Bytes`

Problems: NULL support for booleans is sketchy

## String support

Currently, UDFs with TEXT ENCODING NONE inputs are supported. Typical example:
```
@omnisci('int(Bytes)')
def mystrlen(x):
    return len(x)

# SQL query: select mystrlen(s) from mytable
```

TODO: support for TEXT ENCODING DICT inputs. The working idea is that strings are mapped to integer keys (using `key_for_string`) that are passed to UDF/UDTFs as integer arguments. Support for `string_for_key` needs an implementation.
Typical example:
```
@omnisci('int(Cursor<int, int>, OutputColumn<int>, OutputColumn<int>)')
def similarity(key1, key2, okey1, okey2, out):
    ...

# SQL query: select string_for_key(out0), string_for_key(out1), out2 from table(similarity(cursor(select key_for_string(x), key_for_string(y) from mytable)))
```
TODO: extend the above with a nicer UX so that one could have `select out0, out1, out2 from table(similarity(select x, y from mytable))`.

## Variable input column support, Matrix

Required for modeling ML workflows.

An idea:
```
@omnisci('int32(Columns<double>, OutputColumn<double>)')  # notice plural `Columns`
def rowwisesum(x, y):
    for i in range(x.shape(0)):
        y[i] = 0
        for j in range(x.shape(1)):
            y[i] += x[j][i]
    return x.shape(0)

# SQL query: select out0 from table(rowwisesum(cursor(select * from mytable)))
```
where the number of columns in mytable is arbitrary.

## UDTF execution on GPU does not use parallelism

TODO: 1:1 UDTFs - support UDF semantics for UDTFs

## CPU specific UDF/UDTFs should not disable query execution on GPU

## Automate/simplify UDF/UDTFs definitions to improve UX

- use Runtime UDF/UDTF pathway for C++ Compile-time and Loadtime UDF/UDTFs
- define UDF/UDTF from file or text
- improve numba/omniscidb error messages is a continuous effort

## Support different UDF/UDTF semantics

- 1:1 UDTFs
- User-defined aggregates
- User-defined window functions

## Other

- Bounds checking (static or at runtime)
- Columns of arrays, bytes, ...
- User permissions on defining/using UDF/UDTFs
- Multi-fragment input support
- In-place column support
- Target the [Python Array API standard](https://data-apis.github.io/array-api/latest/API_specification/index.html)
- Document new features in notebook format
- Calling functions of third-party libraries from Runtime UDF/UDTFs