# Bytecode file format

When compiling haxe code for hashlink, the compiler generates a single binary file. The extension of such file is
usually `.hl`, if the app is distributed with a hashlink vm, the bytecode file will be named `hlboot.dat` and will be
found automatically by the main vm executable.

The binary contains everything that's needed to run which is data, type definitions and code. Hashlink will generate
native code for every function on startup (this is actually an AOT JIT if such term exists, everything gets compiled on
startup, not lazily like on the JVM).

The bytecode is entirely typed and contains definition for every possible type in the program (including primitives and
function types). The code is register based per function, a function declares some typed registers to be used by the
instructions.

There are constant pools for signed integers, double precision floating point numbers, strings and bytes.

The bytecode also optionally contains debug info like source file names, lines and variable assignments.

Because most of the values in the structures are of variable size, it is impossible to know the position of anything
without parsing the whole file beforehand.

## Structures

*var* is a [variable size integer](#variable-sized-integers).

### Main structure

| size (bytes/struct)                      | name          | description                                           |
|------------------------------------------|---------------|-------------------------------------------------------|
| 3                                        | `magic`       | "HLB"                                                 |
| 1                                        | `version`     |                                                       |
| *var*                                    | `flags`       | has debug info                                        |
| *var*                                    | `nints`       |                                                       |
| *var*                                    | `nfloats`     |                                                       |
| *var*                                    | `nstrings`    |                                                       |
| *var*                                    | `nbytes`      | if version >= 5                                       |
| *var*                                    | `ntypes`      |                                                       |
| *var*                                    | `nglobals`    |                                                       |
| *var*                                    | `nnatives`    |                                                       |
| *var*                                    | `nfunctions`  |                                                       |
| *var*                                    | `nconstants`  | if version >= 4                                       |
| *var*                                    | `entrypoint`  | findex                                                |
| 4 * `nints`                              | `ints`        | i32 constant pool                                     |
| 8 * `nfloats`                            | `floats`      | f64 constant pool                                     |
| [**strings**](#strings-block)            | `strings`     | string constant pool                                  |
| 4                                        | `bytes_size`  | amount to read for bytes data                         |
| `bytes_size`                             | `bytes_data`  | byte strings data                                     |
| *var* * `nbytes`                         | `bytes_pos`   | pos of byte strings in `bytes_data`                   |
| 4                                        | `ndebugfiles` | if has debug info, number of debug files entries      |
| [**strings**](#strings-block)            | `debugfiles`  | if has debug info                                     |
| `ntypes` * [**type**](#types)            | `types`       | types definitions                                     |
| *var* * `nglobals`                       | `globals`     | types of each globals                                 |
| `nnatives` * [**native**](#natives)      | `natives`     | Native functions to be loaded from external libraries |
| `nfunctions`* [**function**](#functions) | `functions`   | Function definitions                                  |
| `nconstants`* [**constant**](#constants) | `constants`   | Constant definitions                                  |

### Strings block

| size           | name           | description                           |
|----------------|----------------|---------------------------------------|
| 4              | `strings_size` | amount to read next                   |
| `strings_size` | `strings_data` | strings list, zero terminated strings |

### Types

| size | name         | description                               |
|------|--------------|-------------------------------------------|
| 1    | `kind`       | [type kind](#type-kinds)                  |
| *?*  | `definition` | empty or some data based on the type kind |

#### Type kinds

| kind | name                  | description                                                 |
|------|-----------------------|-------------------------------------------------------------|
| 0    | void                  | _no data_                                                   |
| 1    | u8                    | _no data_                                                   |
| 2    | u16                   | _no data_                                                   |
| 3    | i32                   | _no data_                                                   |
| 4    | i64                   | _no data_                                                   |
| 5    | f32                   | _no data_                                                   |
| 6    | f64                   | _no data_                                                   |
| 7    | bool                  | _no data_                                                   |
| 8    | bytes                 | _no data_                                                   |
| 9    | Dyn                   | _no data_, dynamic type, can be anything                    |
| 10   | [Fun](#fun)           | function type / signature                                   |
| 11   | [Obj](#obj)           | object type (haxe class)                                    |
| 12   | Array                 | _no data_, arrays are dynamic                               |
| 13   | Type                  | _no data_, the Type type, for reflection                    |
| 14   | [Ref](#ref)           | reference                                                   |
| 15   | [Virtual](#virtual)   | like an anonymous class                                     |
| 16   | DynObj                | _no data_, like Dyn but it is an object                     |
| 17   | [Abstract](#abstract) | abstract class                                              |
| 18   | [Enum](#enum)         | enum with its variants                                      |
| 19   | [Null](#null)         | Can possibly be null type, types aren't nullable by default |
| 20   | [Method](#method)     | like Fun, but different                                     |
| 21   | [Struct](#struct)     | like Obj, but different                                     |
| 22   | [Packed](#packed)     | Packs the inner structure                                   |

#### Fun

| size            | name    | description                          |
|-----------------|---------|--------------------------------------|
| *var*           | `nargs` |                                      |
| *var* * `nargs` | `args`  | type references of the function args |
| *var*           | `ret`   | return type                          |

##### Function names

As you can see, a function has no name. Its name can be inferred from where it is used though. They are bound as class
methods (protos) or into class fields (bindings), so you can name them from that (after parsing the whole thing).

#### Obj

| size                                  | name        | description                                                      |
|---------------------------------------|-------------|------------------------------------------------------------------|
| *var*                                 | `name`      | string ref                                                       |
| *var*                                 | `super`     | type ref, supertype (can be < 0, -> no supertype)                |
| *var*                                 | `global`    | global ref, global representing the static fields                |
| *var*                                 | `nfields`   | number of fields                                                 |
| *var*                                 | `nprotos`   | number of methods                                                |
| *var*                                 | `nbindings` | number of field bindings                                         |
| `nfields` * [**field**](#field)       | `fields`    | class fields                                                     |
| `nprotos` * [**proto**](#proto)       | `protos`    | class methods                                                    |
| `nbindings` * [**binding**](#binding) | `protos`    | bindings between fields and functions (usually static functions) |

##### Field

Field definition for an Obj or a Virtual

| size  | name   | description           |
|-------|--------|-----------------------|
| *var* | `name` | string ref, name      |
| *var* | `type` | type ref of the field |

###### Field references

Fields references are positive numbers only valid in a given type hierarchy. They are the field index in an array of all
the fields in the hierarchy in order. Example :

```haxe
class A {
  var a: Int;
}

class B extends A {
  var b: Int;
}
```

In this example, the index of the field `b` is 1, while the index of `a` is 0.

A consequence of this system is that you need to traverse the entire type hierarchy to gather all fields to know their indexes.

##### Proto

A class instance method.

| size  | name     | description           |
|-------|----------|-----------------------|
| *var* | `name`   | string ref, name      |
| *var* | `findex` | global function index |
| *var* | `pindex` | ?                     |

##### Binding

Binds a field to a function, usually for static functions or constructors.

| size  | name     | description           |
|-------|----------|-----------------------|
| *var* | `field`  | field ref             |
| *var* | `findex` | global function index |

See [field references](#field-references).

#### Ref

The type of reference : Ref&lt;T>. Same structure as other wrapper types.

| size  | name   | description               |
|-------|--------|---------------------------|
| *var* | `type` | type behind the reference |

#### Virtual

An anonymous data class with fields.

| size                            | name      | description      |
|---------------------------------|-----------|------------------|
| *var*                           | `nfields` | number of fields |
| `nfields` * [**field**](#field) | `fields`  | the fields       |

#### Abstract

| size  | name   | description |
|-------|--------|-------------|
| *var* | `name` | string ref  |

#### Enum

| size  | name          | description                     |
|-------|---------------|---------------------------------|
| *var* | `name`        | string ref                      |
| *var* | `global`      |                                 |
| *var* | `nconstructs` | number of constructs (variants) |

##### Construct

| size              | name      | description               |
|-------------------|-----------|---------------------------|
| *var*             | `name`    | string ref                |
| *var*             | `nparams` | number of parameters      |
| *var* * `nparams` | `params`  | type ref, parameters type |

#### Null

Same structure as other wrapper types.

| size  | name   | description |
|-------|--------|-------------|
| *var* | `type` | inner type  |

#### Method

Same structure as [Fun](#fun).

#### Struct

Same structure as [Obj](#obj).

#### Packed

Same structure as other wrapper types.

| size  | name   | description |
|-------|--------|-------------|
| *var* | `type` | inner type  |

### Natives

| size  | name     | description               |
|-------|----------|---------------------------|
| *var* | `lib`    | string ref, lib name      |
| *var* | `name`   | string ref, function name |
| *var* | `type`   | type ref, function type   |
| *var* | `findex` | global function index     |

`lib` is the name of the external library to load. An exception is `std` which points directly to the standard library
present in hashlink. If `lib` contains a `?`, it means the library is optional and can possibly not be present.

### Functions

| size                            | name        | description                                                                     |
|---------------------------------|-------------|---------------------------------------------------------------------------------|
| *var*                           | `type`      | type ref, function type                                                         |
| *var*                           | `findex`    | global function index                                                           |
| *var*                           | `nregs`     | number of registers                                                             |
| *var*                           | `nops`      | number of instructions                                                          |
| *var* * `nregs`                 | `regs`      | registers types                                                                 |
| `nops` * [**opcode**](#opcodes) | `ops`       | instructions                                                                    |
| *?* * `nops`                    | `debuginfo` | if has debug info, complicated encoding for file/line info for each instruction |
| *var*                           | `nassigns`  | if has debug info && version >= 3                                               |
| 2 * *var* * `nassigns`          | `assigns`   | tuples (variable name ref, opcode number)                                       |

### Opcodes

There are 98 different opcodes. I lack the motivation to detail them all here so
look [over there](https://github.com/Gui-Yom/hlbc/blob/master/hlbc/src/opcodes.rs). An opcode is an identifier and a sequence
of arguments. There can be a variable number of arguments, in this case, an argument will indicate the number of
arguments to parse.
The arguments may refer to a register, an index in a pool, a field, a global function index or a jump offset.

#### Jump offsets

Jump offsets counts the number of instructions to jump (not the bytes). They may be negative for a backward jump, in
this case, they always target a `Label` instruction.

### Constants

Constants are used to initialize globals without code.

| size  | name      | description          |
|-------|-----------|----------------------|
| *var* | `global`  | global to initialize |
| *var* | `nfields` | number of fields     |
| *var* | `fields`  | field initializers   |

## About bytecode data types

### Variable sized integers

Since much of the linking in the bytecode happens with integer indexes, most of the integers are encoded in a variable
byte size format spanning 1, 2 or 4 bytes (*var*). This was probably done to save space. You can find an example on how
to
decode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/deser.rs#L41) and to
encode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/ser.rs#L33).

### Function indexes

A function reference is a function index (findex) but unlike other indexes it does not reference a function in the pool
directly, as natives and functions share the findex space. We need to parse the whole file to map findexes to regular
function or native indexes.
