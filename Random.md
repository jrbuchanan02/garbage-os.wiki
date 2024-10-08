## What is this page?

Random describes examples of computer programming / engineering concepts present within Garbage OS along with informal jokes and memes about these examples. I also include explanations of these memes to kill the joke and, more importantly, educate on why one might find the memes ironic, relatable, or funny.

## Index

| list of entries |
| :-------------: |
| [CISC vs RISC](#cisc-vs-risc) |

## CISC vs RISC

Getting the current hardware thread in a "complex" instruction set:

```asm
get_hardware_thread:
    pushf
    pop EAX
    xor EAX, (1 << 21)
    mov EDX, EAX
    push EAX
    popf
    pushf
    pop EAX
    xor EAX, EDX
    jz .no_cpuid
    xor EAX, EAX
    cpuid
    cmp EAX, 0x1F
    jae .v2_extended_topology
    cmp EAX, 0x0B
    jae .v1_extended_topology
    xor EAX, EAX
    inc EAX
    cpuid
    mov EAX, EBX
    shr EAX, 24
    and EAX, 0xFF
    ret
.v1_extended_topology:
    xor EAX, EAX
    add AL, 0x0B
    cpuid
    mov EAX, EDX
    ret
.v2_extended_topology:
    xor EAX, EAX
    mov AL, 0x1F
    cpuid
    mov EAX, EAX
    ret
.no_cpuid:
    xor EAX, EAX
    ret
```
In a "reduced" instruction set
```ASM
get_hardware_thread:
    csrrs a0, mhartid, zero
    jalr zero, 0(ra)
```
### The Explanation

The above code snippets do roughly the exact same thing: they are functions which return the thread id that the function is running on. This meme hits on how, generally speaking, reduced instruction set computing (RISC) architectures outperform complex instruction set (CISC) architectures.

The tradeoff between CISC and RISC is mainly the quantity of instructions: CISC architectures feature a larger variety of more complex instructions while RISC architectures feature simpler instructions and those instructions are typically more similar. The intuition is that RISC architectures require more instructions to achieve the same task. However, since the way computers work is not always intuitive, RISC architectures tend to have improved performance over their CISC counterparts. This unexpected performance boost comes from, among other factors, the instructions just being simpler to interpret: any logic required to parse the instruction wastes space and energy within the CPU design.

To get this information in x86 while only assuming that the code runs on a 32-bit x86 processor, the snippet has to do the following:
1. check for the presence of the CPUID instruction, if not found, then the code (safely) assumes that it runs on thread ID 0
2. if the CPUID instruction exists, the code checks if the processor supports CPUID leaf 0x1F (which contains the most recently available settings for the APIC[^1] ID). If supported, the code returns this APIC ID
3. if CPUID does not support leaf 0x1F, the code checks if it instead supports leaf 0x0B, which, for this function, returns identical information. Intel recommends that any code which would use leaf 0x0B uses leaf 0x1F if available. Otherwise, this branch is identical to the branch for leaf 0x1F
4. if CPUID supports neither leaves 0x0B nor 0x1F, then CPUID leaf 0x01 reports an 8-bit APIC ID and the function returns that information instead.

Wow! That's really complicated, what would a reduced instruction set require?
Well, RISC-V simply reads the "machine hardware thread ID" (mhartid) Control Status Register and returns that value.

This meme plays on the intuition that a complex instruction set will have functions containing fewer instructions than their reduced instruction set counterparts. While this association rarely exists in the first place, RISC instruction sets tend to have significantly fewer instructions required for system management (especially when our program makes minimal assumptions about the processor features). The x86 code snippet is 35 instructions long (though this number could easily be reduced) while the RISC-V code snippet which does (pretty much) the exact same thing is a mere 2 instructions long.

[^1]: APIC stands for Advanced Programmable Interrupt Controller

