# Bytecode file format

When compiling haxe code for hashlink, the compiler generates a single binary file. The extension of such file is usually `.hl`, if the app is distributed with a hashlink vm, the bytecode file will be named `hlboot.dat` and will be found automatically by the main vm executable.

The binary contains everything that's needed to run which is data, type definitions and code. Hashlink will generate native code for every function on startup (this is actually an AOT JIT if such term exists, everything gets compiled on startup, not lazily like on the JVM).

The bytecode is entirely typed and contains definition for every possible type in the program (including primitives and function types). The code is register based per function, a function declares some typed registers to be used by the instructions.

There are constant pools for signed integers, double precision floating point numbers, strings and bytes.

The bytecode also optionally contains debug info like source file names, lines and variable assignments.

Because most of the values in the structures are of variable size, it is impossible to know the position of anything without parsing the whole file beforehand.

## Structures

### Main structure

| size (bytes/struct) | name          | description                                      |
|---------------------|---------------|--------------------------------------------------|
| 3                   | `magic`       | "HLB"                                            |
| 1                   | `version`     |                                                  |
| *var*               | `flags`       | has debug info                                   |
| *var*               | `nints`       |                                                  |
| *var*               | `nfloats`     |                                                  |
| *var*               | `nstrings`    |                                                  |
| *var*               | `nbytes`      | if version >= 5                                  |
| *var*               | `ntypes`      |                                                  |
| *var*               | `nglobals`    |                                                  |
| *var*               | `nnatives`    |                                                  |
| *var*               | `nfunctions`  |                                                  |
| *var*               | `nconstants`  | if version >= 4                                  |
| *var*               | `entrypoint`  | findex                                           |
| 4 * `nints`         | `ints`        | i32 constant pool                                |
| 8 * `nfloats`       | `floats`      | f64 constant pool                                |
| **strings**         | `strings`     | string constant pool                             |
| 4                   | `bytes_size`  | amount to read for bytes data                    |
| `bytes_size`        | `bytes_data`  | byte strings data                                |
| *var* * `nbytes`    | `bytes_pos`   | pos of byte strings in `bytes_data`              |
| 4                   | `ndebugfiles` | if has debug info, number of debug files entries |
| **strings**         | `debugfiles`  | if has debug info                                |
| `ntypes` * **type** | `types`       | types definitions                                |

### Strings block

| size           | name           | description                           |
|----------------|----------------|---------------------------------------|
| 4              | `strings_size` | amount to read next                   |
| `strings_size` | `strings_data` | strings list, zero terminated strings |

### Types

| size | name         | description                               |
|------|--------------|-------------------------------------------|
| 1    | `kind`       | type kind                                 |
| *?*  | `definition` | empty or some data based on the type kind |

#### Type kinds

| kind | name     | data?        |
|------|----------|--------------|
| 0    | void     |              |
| 1    | u8       |              |
| 2    | u16      |              |
| 3    | i32      |              |
| 4    | i64      |              |
| 5    | f32      |              |
| 6    | f64      |              |
| 7    | bool     |              |
| 8    | bytes    |              |
| 9    | Dyn      |              |
| 10   | Fun      | [data](#fun) |
| 11   | Obj      | [data](#obj) |
| 12   | Array    |              |
| 13   | Type     |              |
| 14   | Ref      | yes          |
| 15   | Virtual  | yes          |
| 16   | DynObj   |              |
| 17   | Abstract | yes          |
| 18   | Enum     | yes          |
| 19   | Null     | yes          |
| 20   | Method   | yes          |
| 21   | Struct   | yes          |

#### Fun

| size            | name    | description                          |
|-----------------|---------|--------------------------------------|
| *var*           | `nargs` |                                      |
| *var* * `nargs` | `args`  | type references of the function args |
| *var*           | `ret`   | return type                          |


#### Obj

| size            | name    | description                          |
|-----------------|---------|--------------------------------------|
| *var*           | `name`  | string ref                           |



## About bytecode data types

### Variable sized integers

Since much of the linking in the bytecode happens with integer indexes, most of the integers are encoded in a variable byte size format spanning 1, 2 or 4 bytes. This was probably done to save space. You can find an example on how to decode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/deser.rs#L41) and to encode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/ser.rs#L33).

### Function indexes

A function reference is a function index (findex) but unlike other indexes it does not reference a function in the pool directly, as natives and functions share the findex space. We need to parse the whole file to map findexes to regular function or native indexes.