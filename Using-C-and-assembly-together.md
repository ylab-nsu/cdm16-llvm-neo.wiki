In this guide you will learn how to include assembly code in your C projects.

## Prerequisites
This guide assumes that you have set up a project, as described in [[Setting up a project]].

# Introduction
It is often useful to write performance-critical code in assembly. Some code, like task switching, is just impossible to write in C, and has to be written in assembly.

Let's pretend that you have a software multiplication algorithm written in Cocas assembly that you want to use in your C project:
```asm
rsect mul_i16

mul_i16>
    ldi r2, 0
    cmp r1, 0
    bz mul_i16_end
mul_i16_loop_body:
    shr r1
    bcc mul_i16_skip_add
    add r0, r2, r2
mul_i16_skip_add:
    shl r0
    cmp r1, 0
    bnz mul_i16_loop_body
mul_i16_end:
    move r2, r0
    rts

end.
```

There are several ways you can go about doing so.

> [!NOTE]
> This is just an example. Do not use this in your project. [`cdm-builtins`](./Standard-library) already provides a software multiplication algorithm which is called when you use the `*` operator in C.

# Separate files
Aside from C, Clang can also recognize and process assembly code and produce regular object files. Create a new file in the `src` directory. Name it `src/algorithm/arith.asm` and put the assembly code in the new file.

Create a corresponding C header file named `src/algorithm/arith.h` with a prototype for the function. See [[CDM ABI]] for information on the calling convention used by the compiler.
```c
int mul_i16(int a, int b);
```

Now modify your `Makefile` and add `algorithm/arith.asm` to the `ASM_SOURCES` variable, which holds the list of assembly source files.
```Makefile
ASM_SOURCES := algorithm/arith.asm
```

That's it. The steps are the same for both targets. Obviously, for the ELF target, the contents of `src/algorithm/arith.asm` would be slightly different. See [[LLVM targets]] for information on syntax differences.

# Inline assembly
Another option you have is to include assembly snippets directly in your C code with inline assembly.

Define a regular C function and use an inline assembly block in its body:
```c
int mul_i16(int a, int b) {
    int result;
    __asm__("ldi %[res], 0\n\t"
            "cmp %[b], 0\n\t"
            "bz mul_i16_end%=\n\t"
            "mul_i16_loop_body%=:\n\t"
            "shr %[b]\n\t"
            "bcc mul_i16_skip_add%=\n\t"
            "add %[a], %[res], %[res]\n\t"
            "mul_i16_skip_add%=:\n\t"
            "shl %[a]\n\t"
            "cmp %[b], 0\n\t"
            "bnz mul_i16_loop_body%=\n\t"
            "mul_i16_end%=:"
            : [res] "=r"(result), [a] "+r"(a), [b] "+r"(b));
    return result;
}
```

Inline assembly blocks have input and output parameters. There are different types of parameters, but the most common type is `"r"`, which binds a compiler-allocated register to a local variable. In this example, there is an output register named `[res]` bound to the variable `result`, and two in/out registers also bound to variables. These registers are referenced inside the assembly block with `%[res]`, `%[a]` and `%[b]`.

All labels are suffixed with `%=`. This pattern expands to a unique identifier for the current instance of the inline assembly block. This is a requirement for inline assembly blocks, because the compiler may insert them multiple times, causing a name conflict. When using the ELF target, you can also use [local numeric symbol names](https://ftp.gnu.org/old-gnu/Manuals/gas-2.9.1/html_node/as_48.html#Local%20Symbol%20Names).

For more information on inline assembly blocks, see [Extended Asm](https://gcc.gnu.org/onlinedocs/gcc/Extended-Asm.html) in GCC docs.

> [!NOTE]
> When a function body consists of a single inline assembly block (like in this example), it makes sense to make it a naked function by applying `__attribute__((naked))`. You will have to write your own prologue/epilogue sequences in assembly. See [Common Attributes](https://gcc.gnu.org/onlinedocs/gcc/Common-Attributes.html) in GCC docs.