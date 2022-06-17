# Bytecode file format

When compiling haxe code for hashlink, the compiler generates a single binary file. The extension of such file is usually `.hl`, if the app is distributed with a hashlink vm, the bytecode file will be named `hlboot.dat` and will be found automatically by the main vm executable.

The binary contains everything that's needed to run which is data, type definitions and code. Hashlink will generate native code for every function on startup (this is actually an AOT JIT if such term exists, everything gets compiled on startup, not lazily like on the JVM).

The bytecode is entirely typed and contains definition for every possible type in the program (including primitives and function types). The code is register based per function, a function declares some typed registers to be used by the instructions.

There are constant pools for signed integers, double precision floating point numbers, strings and bytes.

The bytecode also optionally contains debug info like source file names and line and variable assignments.

## Notes about bytecode data types

### Variable sized integers

As much of the linking in the bytecode happens with integer indexes, most of the integers are encoded in a variable byte size format spanning 1, 2 or 4 bytes. This was probably done to save space. You can find an example on how to decode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/deser.rs#L41) and to encode one [here](https://github.com/Gui-Yom/hlbc/blob/71212fa56cf52e4688e0468b8340a9e7f4bb6d6d/src/ser.rs#L33).