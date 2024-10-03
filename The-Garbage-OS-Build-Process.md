# The Build Process

As you might have guessed from the title, Garbage OS has a build process worthy of documenting in a wiki page. Unlike most C/C++ programs, which can 
get away with a just whatever compiler the build process finds on the system, Garbage OS really cares exactly how its code will be outputted. Moreover,
since you can't run x86 code on an ARM processor, Garbage OS really cares about which architecture it targets. 

To give Garbage OS control over its own build process, its Makefile clones and builds GCC and GNU binutils from source. Garbage OS then installs these 
cross-compilation builds into the appropriate directories in the dependencies folder. Garbage OS builds GCC 14.2 and binutils 2.43 to make elf-targets
for each of its target architectures. 