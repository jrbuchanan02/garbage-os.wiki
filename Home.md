# Welcome to the dlang-os wiki!


***

## Table of Contents

1. [Table of Contents (LOL)](#table-of-contents)
2. [Disclaimer](#disclaimer)
3. [Dlang-OS and its End goal](#dlang-os-and-its-end-goal)


# Disclaimer

> This software comes with NO WARRANTY, EXPRESS OR IMPLIED
Source: "Lesser General Public License"

As the quote states, Dlang-OS (or, in the correct context, DOS), comes with no warranty, nor do I state that it has a warranty, nor do I imply that it has a warranty. __*I am not responsible for any damages that Dlang-OS incurs, if you genuinely think that I would be, you should not use Dlang-OS*__. 

# Dlang-OS and its End Goal

The end goal of Dlang-OS is to create an operating system with a built-in garbage collector service to evaluate whether it would be a potentially viable addition to existing operating systems such as the Linux kernel, Microsoft(c) Windows(tm), or mac os(tm).

To determine how successful the concept is, these items will be tested:
- Stability when running applications utilizing the D-runtime, or, minimally, the D garbage collection service. 
- Stability when running applications that utilize the C-runtime, which does not utilize the D garbage collection service, if any at all.
- Resource usage when running these applications and when garbage collection occurs. 