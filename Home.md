Welcome to the elfspirit wiki!

ELF static analysis and injection framework that parse, manipulate, patch and camouflage ELF files. You can use **elfspirit** to delve deeper into the ELF format, or freely manipulate every byte of the ELF file. From virtual CTF to actual virus research, from user mode programs to rootkits, there is a foothold for elfspirit.

```shell                                                                          
┌──(kali㉿kali)-[~/Tools/elfspirit]
└─$ elfspirit                                 
Current version: 1.8.2
Usage: elfspirit [function] [option]<argument>... ELF
Currently defined functions:
  parse            Parse ELF file statically like readelf
  addelfinfo       Add ELF info to firmware for IDA
  joinelf          Connect bin in firmware for IDA
  extract          Extract binary fragments from the target file, like `dd` command
  edit             Modify section information
  infect           infect ELF
  delshtab         Delete section header table
  addsec           Add a section in a ELF file
  delsec           Delete a section of ELF file
  injectso         Inject dynamic link library statically 
Currently defined options:
  -n, --section-name=<section name>         Set section name
  -z, --section-size=<section size>         Set section size
  -f, --file-name=<file name>               File containing code(e.g. so, etc.)
  -s, --string-name=<string name>           String value
  -c, --configure-name=<file name>          File containing configure(e.g. json, etc.)
  -a, --architecture=<ELF architecture>     ELF architecture
  -m, --class=<ELF machine>                 ELF class(e.g. 32bit, 64bit, etc.)
      --value=<math value>                  Reserve value(e.g. 7=111=rwx)
  -e, --endian=<ELF endian>                 ELF endian(e.g. little, big, etc.)
  -b, --base=<ELF base address>             ELF base address
  -o, --offset=<injection offset>           Offset of injection point
  -i, --row=<object index>                  Index of the object to be read or written
  -j, --column=<vertical axis>              The vertical axis of the object to be read or written
  -l, --length=<string length>              Display the maximum length of the string
  -v, --version-libc=<libc version>         Libc.so or ld.so version
  -h, --help[={none|English|Chinese}]       Display this output
  -A, (no argument)                         Display all ELF file infomation
  -H, (no argument)                         Display | Edit ELF file header
  -S, (no argument)                         Display | Edit the section header
  -P, (no argument)                         Display | Edit the program header
  -B, (no argument)                         Display | Edit .symtab information
  -D, (no argument)                         Display | Edit .dynsym information
  -L, (no argument)                         Display | Edit .dynamic information
  -R, (no argument)                         Display | Edit relocation section
  -I, (no argument)                         Display | Edit pointer(e.g. .init_array, etc.)
  -G, (no argument)                         Display hash table
Detailed Usage: 
  elfspirit parse    [-A|H|S|P|B|D|R|I|G] ELF
  elfspirit edit     [-H|S|P|B|D|R|I] [-i]<row> [-j]<column> [-m|-s]<int|string value> ELF
  elfspirit addsec   [-n]<section name> [-z]<section size> [-o]<offset(optional)> ELF
  elfspirit delsec   [-n]<section name> ELF
                     [-c]<multi section name> ELF
  elfspirit delshtab ELF
  elfspirit injectso [-n]<section name> [-f]<so name> [-c]<configure file>
                     [-v]<libc version> ELF
  elfspirit addelfinfo [-a]<arm|x86> [-m]<32|64> [-e]<little|big> [-b]<base address>
                     ELF
  elfspirit joinelf  [-a]<arm|x86> [-m]<32|64> [-e]<little|big> [-c]<configuration file>
                     OUT_ELF
  elfspirit extract  [-n]<section name> ELF
  elfspirit extract  [-o]<file offset> [-z]<size> ELF
  elfspirit hook [-s]<hook symbol> [-f]<new function bin> [-o]<new function start offset> ELF
  elfspirit exe2so [-s]<symbol> [-m]<function offset> [-z]<function size> ELF
  elfspirit --edit-section-flags [-i]<row of section> [-m]<permission> ELF
  elfspirit --edit-segment-flags [-i]<row of segment> [-m]<permission> ELF
  elfspirit --edit-pointer [-n]<section name> [-i]<index of item> [-m]<pointer value> ELF
  elfspirit --set-interpreter [-s]<new interpreter> ELF
  elfspirit --set-rpath [-s]<rpath> ELF
  elfspirit --set-runpath [-s]<runpath> ELF
  elfspirit --add-section [-z]<size> ELF
  elfspirit --add-segment [-z]<size> ELF
  elfspirit --infect-silvio [-s]<shellcode> [-z]<size> ELF
  elfspirit --infect-skeksi [-s]<shellcode> [-z]<size> ELF
  elfspirit --infect-data [-s]<shellcode> [-z]<size> ELF

```
