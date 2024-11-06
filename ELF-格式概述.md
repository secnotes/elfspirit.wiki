# 大体结构

ELF（xecutable Linkable Format） 是Linux规定的可执行文件格式，分为程序头、段、节等若干部分，如下所示。关于每个部分的结构定义，可以在内核头文件 [elf.h](https://github.com/torvalds/linux/blob/master/include/uapi/linux/elf.h) 中找到。

<img src="https://github.com/user-attachments/assets/066eaca4-6bba-4f04-a48a-e467d1d02ba4" width="400" />

> An ELF file has two views: the program header shows the segments used at run time, whereas the section header lists the set of sections. ELF文件有两个视图：程序头显示运行时使用的段，而节头列出节。请注意，中文所说的段，实际上应该翻译为节（Section），真正的段（Segment）是由若干个节组成。如下所示，Program Header Table就是我们所说的段表，Section 就是我们所说的节表。

操作系统加载器（Loader）先解析 ELF 头，根据头找到相应的段/节表信息，进而定位到 ELF 相应位置解析。知名 ELF 解析工具 `readelf` 也使用了相同的原理，就像剥洋葱一样，层层递进。我们可以使用 readelf 或者 elfspirit 解析 ELF 头信息。

```shell
tom@virtualmachine1:~/Tools$ elfspirit parse -H myelf 
 [+] ELF64 Header
     0 ~ 15bit ----------------------------------------------
     Magic:  7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00
            ELF E  L  F  |  |  |  |  |
                  32/64bit  |  |  |  |
            little/big endian  |  |  |
                         os type  |  |
                        ABI version  |
            byte index of padding bytes
     16 ~ 63bit ---------------------------------------------
     [ 0] e_type:                     0x3 (A shared object)
     [ 1] e_machine:                 0x3e (Intel 80386)
     [ 2] e_version:                  0x1 (Current version)
     [ 3] e_entry:                 0x1060 (Entry point address)
     [ 4] e_phoff:                   0x40 (Start of program headers)
     [ 5] e_shoff:                 0x3698 (Start of section headers)
     [ 6] e_flags:                  (nil)
     [ 7] e_ehsize:                  0x40 (Size of this header)
     [ 8] e_phentsize:               0x38 (Size of program headers)
     [ 9] e_phnum:                    0xd (Number of program headers)
     [10] e_shentsize:               0x40 (Size of section headers)
     [11] e_shnum:                   0x1f (Number of section headers)
     [12] e_shstrndx:                0x1e (Section header string table index)
```

找到头之后，也就找到了段和节的入口

```shell
elfspirit parse -P myelf
tom@virtualmachine1:~/Tools$ elfspirit parse -P myelf 
 [+] Program Header Table
     [Nr] Type              Offset Virtaddr Physaddr  Filesiz   Memsiz Flg  Align
     [ 0] PT_PHDR         00000040 00000040 00000040 000002d8 000002d8 R        8
     [ 1] PT_INTERP       00000318 00000318 00000318 0000001c 0000001c R        1
     [ 2] PT_LOAD         00000000 00000000 00000000 00000628 00000628 R     4096
     [ 3] PT_LOAD         00001000 00001000 00001000 00000181 00000181 R E   4096
     [ 4] PT_LOAD         00002000 00002000 00002000 000000f4 000000f4 R     4096
     [ 5] PT_LOAD         00002db8 00003db8 00003db8 00000258 00000260 RW    4096
     [ 6] PT_DYNAMIC      00002dc8 00003dc8 00003dc8 000001f0 000001f0 RW       8
     [ 7] PT_NOTE         00000338 00000338 00000338 00000030 00000030 R        8
     [ 8] PT_NOTE         00000368 00000368 00000368 00000044 00000044 R        4
     [ 9] Unkown          00000338 00000338 00000338 00000030 00000030 R        8
     [10] Unkown          00002014 00002014 00002014 00000034 00000034 R        4
     [11] PT_GNU_STACK    00000000 00000000 00000000 00000000 00000000 RW      16
     [12] Unkown          00002db8 00003db8 00003db8 00000248 00000248 R        1
 [+] Section to segment mapping
     [ 0]
     [ 1] .interp
     [ 2] .interp .note.gnu.property .note.gnu.build-id .note.ABI-tag .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt
     [ 3] .init .plt .plt.got .plt.sec .text .fini
     [ 4] .rodata .eh_frame_hdr .eh_frame
     [ 5] .init_array .fini_array .dynamic .got .data .bss
     [ 6] .dynamic
     [ 7] .note.gnu.property
     [ 8] .note.gnu.build-id .note.ABI-tag
     [ 9] .note.gnu.property
     [10] .eh_frame_hdr
     [11]
     [12] .init_array .fini_array .dynamic .got
```

# 常见的段

常量 | 值 | 含义
-- | -- | --
SHT_NULL | 0 | 无效段
SHT_PROGBITS | 1 | 程序段、代码段、数据段都是这种类型
SHT_SYMTAB | 2 | 该段的内容为符号表
SHT_STRTAB | 3 | 该段的内容为字符串表
SHT_RELA | 4 | 重定位表，包含重定位信息
SHT_HASH | 5 | 符号表的哈希表
SHT_DYNAMIC | 6 | 动态链接信息
SHT_NOTE | 7 | 提示性信息
SHT_NOBITS | 8 | 表示该段在文件中没有内容。如：bss段
SHT_REL | 9 | 该段包含了重定位信息
SHT_SHLIB | 10 | 保留
SHT_DNYSYM | 11 | 动态链接的符号表

# 常见的节
段名 | 类型 | 标志位 | 说明
-- | -- | -- | --
.text | SHT_PROGBITS | SHF_ALLOC + SHF_EXECINSTR | 代码段 存放程序的可执行代码
.data.data1 | SHT_PROGBITS | SHF_ALLOC + SHF_EXECINSTR | 数据段 存放如下内容：① 显示初始化为非0的局部静态变量② 显示初始化为非0的全局变量
.rela.text.rel.text | SHT_RELA |   | 代码段重定位表 存在于目标中间文件（又称可重定位文件，*.o）中，用于链接时重定位（为静态重定位）
.rela.data.rel.data | SHT_RELA |   | 数据段重定位表 存在于目标中间文件（又称可重定位文件，*.o）中，用于链接时重定位（为静态重定位）
.rodata.rodata1 | SHT_PROGBITS | SHF_ALLOC | 只读数据段 存放如下内容：① 字符串常量② 全局const变量
.bss | SHT_NOBITS | SHF_ALLOC + SHF_WRITE | bss段这个段在程序运行时，在内存中会被清零在ELF文件中不占用空间 存放如下内容：① 未初始化的全局变量② 未初始化的局部静态变量③ 显示初始化为0的局部静态变量④ 显示初始化为0的全局变量
.tdata |   | SHF_ALLOC + SHF_WRITE | 用来保存线程局部存储的初始化数据。默认情况下，每次进程启动新的线程时，系统会产生一份.tdata副本。
.tbss |   | SHF_ALLOC + SHF_WRITE | 用来保存线程局部存储的未初始化数据。默认情况下，每次进程启动新的线程时，系统会产生一份.tbss副本，并将它的内容初始化为0。
.data.rel.ro |   | SHF_ALLOC（SHF_WRITE） | 保存的是程序的只读数据，与.rodata类似，唯一不同的是它在重定位时会被改写，然后将会被置为只读。
.dynamic | SHT_DYNAMIC | SHF_ALLOC + SHF_WRITE注：在某些系统，可能是只读的，没有SHF_WRITE标志位 | 动态链接信息 ① 依赖于哪些共享对象② 动态链接符号表（.dynsym）的位置③ 动态链接重定位表（.rela.dyn）的位置④ 共享对象初始化代码的地址
.plt |   | SHF_ALLOC + SHF_EXECINSTR | PLT(Procedure Linkage Table，程序链接表)用于支持延迟绑定，这些指令是用来计算外部函数的最终地址
.got |   | SHF_ALLOC + SHF_WRITE | 全局偏移表 (Global Offset Table，GOT)存放外部变量的地址 GOT表中的地址需要动态链接器在装载模块，进行地址重定位时进行填充。在访问外部符号，可以先通过相对地址找到GOT表中相关的项，再从中取出最终地址
.got.plt |   | SHF_ALLOC + SHF_WRITE | 使用PLT（Procedure Linkage Table，过程链接表）来实现对外部函数延迟绑定（函数第一次调用到时才进行绑定）以此来提升程序的启动速度 第一项保存的是“.dynamic”段的地址第二项保存的是本模块的ID第三项保存的是_dl_runtime_resolve()的地址第N项保存的是运用plt段的指令计算得到的外部函数的最终地址（动态链接器重定位得到外部函数的地址后，会写入在这里）
.rela.dyn.rel.dyn | SHT_RELA | SHF_ALLOC | .dynsym段的重定位表 对数据引用的修正，它所修正的位置存放在“.got”以及数据段
.rela.plt.rel.plt | SHT_RELA | SHF_ALLOC | .plt段的重定位表对函数引用的修正，它所修正的位置存放在“.got.plt”
.dynstr |   | SHF_ALLOC | 动态符号字符串表（Dynamic String Table） 存放动态链接符号的符号名
.dynsym |   | SHF_ALLOC | 动态符号表（Dynamic Symbol Table） ① 导入符号（Import Symbol）② 导出符号（Export Symbol） 编译选项开启：-fvisibility=hidden -fvisibility-inlines-hidden，默认不导出so中的符号 mac机器上，可使用-exported_symbols和-unexported_symbols进行符号导出的更精确控制// 仅导出白名单exported_symbols.txt中的符号（支持通配符）-exported_symbols_list /Users/admin/MyGame/exported_symbols.txt // 不导出黑名单unexported_symbols.txt中的符号（支持通配符）-unexported_symbols_list /Users/admin/MyGame/unexported_symbols.txt txt表内容形如：*physx*png_set_rowsJava_com_*
.hash | SHT_HASH | SHF_ALLOC | 动态符号哈希表 提升动态符号的查找效率
.comment | SHT_PROGBITS |   | 注释信息段  存放的是编译器版本信息，比如字符串："GCC:(GNU)4.2.0"
.init |   | SHF_ALLOC + SHF_EXECINSTR | 程序执行前的初始化代码，这些代码早于main函数被执行，多数被用作实现C++全局构造
.fini |   | SHF_ALLOC + SHF_EXECINSTR | 程序退出时执行的代码，这些代码晚于main函数执行，多数被用作实现C++全局析构
.init_array | SHT_PROGBITS | SHF_ALLOC + SHF_EXECINSTR | 包含一些程序或共享对象刚开始初始化时所须要执行的函数指针
.fini_array | SHT_PROGBITS | SHF_ALLOC + SHF_EXECINSTR | 包含一些程序或共享对象退出时须要执行的函数指针
.preinit_array |   |   | 保存的是早于初始化阶段执行的函数指针数组，这些函数会在.init_array的函数指针数组之前被执行
.ctors |   |   | 保存的是全局构造函数指针
.dtors |   |   | 保存的是全局析构函数指针
.interp | SHT_PROGBITS |   | 包含动态链接器的路径（如：/lib/ld-linux.so.2）interp是interpreter（解释器）的缩写 系统在对可执行文件进行加载时，会从该段寻找并装载该可执行文件所需的动态链接器。
.shstrtab | SHT_STRTAB |   | 段表字符串表（Section String Table）用于存放各个段的名字
.note.GNU-stack | SHT_NOTE |   | 堆栈提示段
.note.android.ide | SHT_NOTE |   | 记录使用的android ndk的版本
.note.gnu.build-id | SHT_NOTE |   | 链接时的唯一标识
.note.ABI-tag | SHT_NOTE |   | 指定程序的ABI
.eh_frame | SHT_PROGBITS |   | c++异常处理相关的内容   详见：Exception Frames 异常时栈帧unwind信息（Exception Handling Frame unwinding information）Call Frame Information（CFI）信息，保存了函数的调用关系，可以用于异常发生后的栈回溯 编译时，带上-funwind-tables，可以去除该段-fno-asynchronous-unwind-tables
.eh_frame_hdr | SHT_PROGBITS |   | c++异常处理相关的内容 包含了对.eh_frame的补充信息① 一个指针指向.eh_frame包含的数据起始地址② 指向.eh_frame记录的指针的二分查找表
.gcc_except_table | SHT_PROGBITS |   | try catch异常处理相关的信息：如异常时的对象清理逻辑
.jcr |   |   | Java类注册信息
.gnu.version |   |   | 符号版本相关 所有动态符号的版本信息，它和.dynsym是一一对应的为0表示内部定义的local的符号，1表示内部定义的global符号其他的值则来自于.gnu_version_d的Index和.gnu_version_r的Version，前者表示导出的符号版本信息，后者表示导入的符号版本信息
.gnu.version_d |   |   | 符号版本相关 版本定义信息
.gnu.version_r |   |   | 符号版本相关
.debug_str  .debug_loc  .debug_abbrev  .debug_info  .debug_ranges  .debug_macinfo  .debug_line.debug_aranges | SHT_PROGBITS |   | 调试信息 ELF采用DWARF（Debug With Arbitrary Record Format）的标准调试信息格式来存放调试信息
.symtab | SHT_SYMTAB | 如果有其他装载的段用到该段，则有SHF_ALLOC标志位 | 符号表（Symbol Table）保存链接时所需要的符号信息
.strtab | SHT_STRTAB | 如果有其他装载的段用到该段，则有SHF_ALLOC标志位 | 字符串表（String Table）通常是符号表里的符号名所需要的字符串 注：目标中间文件（又称可重定位文件，*.o）也存在该段

<!--EndFragment-->
</body>
</html>
段名	类型	标志位	说明
.text	SHT_PROGBITS	
SHF_ALLOC + SHF_EXECINSTR

代码段

 

存放程序的可执行代码

.data

.data1

SHT_PROGBITS	
SHF_ALLOC + SHF_EXECINSTR

数据段

 

存放如下内容：

① 显示初始化为非0的局部静态变量

② 显示初始化为非0的全局变量

.rela.text

.rel.text

SHT_RELA	 	
代码段重定位表

 

存在于目标中间文件（又称可重定位文件，*.o）中，用于链接时重定位（为静态重定位）

.rela.data

.rel.data

SHT_RELA	 	
数据段重定位表

 

存在于目标中间文件（又称可重定位文件，*.o）中，用于链接时重定位（为静态重定位）

.rodata

.rodata1

SHT_PROGBITS	
SHF_ALLOC

只读数据段

 

存放如下内容：

① 字符串常量

② 全局const变量

.bss	SHT_NOBITS	
SHF_ALLOC + SHF_WRITE

bss段

这个段在程序运行时，在内存中会被清零

在ELF文件中不占用空间

 

存放如下内容：

① 未初始化的全局变量

② 未初始化的局部静态变量

③ 显示初始化为0的局部静态变量

④ 显示初始化为0的全局变量

.tdata	 	SHF_ALLOC + SHF_WRITE	
用来保存线程局部存储的初始化数据。

默认情况下，每次进程启动新的线程时，系统会产生一份.tdata副本。

.tbss	 	SHF_ALLOC + SHF_WRITE	
用来保存线程局部存储的未初始化数据。

默认情况下，每次进程启动新的线程时，系统会产生一份.tbss副本，并将它的内容初始化为0。

.data.rel.ro	 	SHF_ALLOC（SHF_WRITE）	保存的是程序的只读数据，与.rodata类似，唯一不同的是它在重定位时会被改写，然后将会被置为只读。
.dynamic	SHT_DYNAMIC	
SHF_ALLOC + SHF_WRITE

注：在某些系统，可能是只读的，没有SHF_WRITE标志位

动态链接信息

 

① 依赖于哪些共享对象

② 动态链接符号表（.dynsym）的位置

③ 动态链接重定位表（.rela.dyn）的位置

④ 共享对象初始化代码的地址

.plt	 	SHF_ALLOC + SHF_EXECINSTR	
PLT(Procedure Linkage Table，程序链接表)

用于支持延迟绑定，这些指令是用来计算外部函数的最终地址

.got	 	SHF_ALLOC + SHF_WRITE	
全局偏移表 (Global Offset Table，GOT)

存放外部变量的地址

 

GOT表中的地址需要动态链接器在装载模块，进行地址重定位时进行填充。

在访问外部符号，可以先通过相对地址找到GOT表中相关的项，再从中取出最终地址

.got.plt	 	SHF_ALLOC + SHF_WRITE	
使用PLT（Procedure Linkage Table，过程链接表）来实现对外部函数延迟绑定（函数第一次调用到时才进行绑定）

以此来提升程序的启动速度

 

第一项保存的是“.dynamic”段的地址
第二项保存的是本模块的ID
第三项保存的是_dl_runtime_resolve()的地址

第N项保存的是运用plt段的指令计算得到的外部函数的最终地址（动态链接器重定位得到外部函数的地址后，会写入在这里）

.rela.dyn

.rel.dyn

SHT_RELA	SHF_ALLOC	
.dynsym段的重定位表

 

对数据引用的修正，它所修正的位置存放在“.got”以及数据段

.rela.plt

.rel.plt

SHT_RELA	SHF_ALLOC	
.plt段的重定位表

对函数引用的修正，它所修正的位置存放在“.got.plt”

.dynstr	 	SHF_ALLOC	
动态符号字符串表（Dynamic String Table）

 

存放动态链接符号的符号名

.dynsym	 	SHF_ALLOC	
动态符号表（Dynamic Symbol Table）

 

① 导入符号（Import Symbol）

② 导出符号（Export Symbol）

 

编译选项开启：-fvisibility=hidden -fvisibility-inlines-hidden，默认不导出so中的符号

 

mac机器上，可使用-exported_symbols和-unexported_symbols进行符号导出的更精确控制

// 仅导出白名单exported_symbols.txt中的符号（支持通配符）

-exported_symbols_list /Users/admin/MyGame/exported_symbols.txt 

// 不导出黑名单unexported_symbols.txt中的符号（支持通配符）

-unexported_symbols_list /Users/admin/MyGame/unexported_symbols.txt 

txt表内容形如：

*physx*
png_set_rows
Java_com_*

.hash	SHT_HASH	
SHF_ALLOC 

动态符号哈希表

 

提升动态符号的查找效率

.comment	SHT_PROGBITS	
 

注释信息段 

 

存放的是编译器版本信息，比如字符串："GCC:(GNU)4.2.0"

.init	 	SHF_ALLOC + SHF_EXECINSTR	
程序执行前的初始化代码，这些代码早于main函数被执行，多数被用作实现C++全局构造

.fini	 	SHF_ALLOC + SHF_EXECINSTR	程序退出时执行的代码，这些代码晚于main函数执行，多数被用作实现C++全局析构
.init_array	SHT_PROGBITS	
SHF_ALLOC + SHF_EXECINSTR

包含一些程序或共享对象刚开始初始化时所须要执行的函数指针

.fini_array	SHT_PROGBITS	SHF_ALLOC + SHF_EXECINSTR	包含一些程序或共享对象退出时须要执行的函数指针
.preinit_array	 	 	保存的是早于初始化阶段执行的函数指针数组，这些函数会在.init_array的函数指针数组之前被执行
.ctors	 	 	
保存的是全局构造函数指针

.dtors	 	 	
保存的是全局析构函数指针

.interp	SHT_PROGBITS	 	
包含动态链接器的路径（如：/lib/ld-linux.so.2）

interp是interpreter（解释器）的缩写

 

系统在对可执行文件进行加载时，会从该段寻找并装载该可执行文件所需的动态链接器。

.shstrtab	SHT_STRTAB	 	
段表字符串表（Section String Table）

用于存放各个段的名字

.note.GNU-stack	SHT_NOTE	 	堆栈提示段
.note.android.ide	SHT_NOTE	 	记录使用的android ndk的版本
.note.gnu.build-id	SHT_NOTE	 	链接时的唯一标识
.note.ABI-tag	SHT_NOTE	 	指定程序的ABI
.eh_frame	SHT_PROGBITS	 	
c++异常处理相关的内容   详见：[Exception Frames](https://refspecs.linuxfoundation.org/LSB_3.0.0/LSB-PDA/LSB-PDA/ehframechpt.html)

 

异常时栈帧unwind信息（Exception Handling Frame unwinding information）

Call Frame Information（CFI）信息，保存了函数的调用关系，可以用于异常发生后的栈回溯

 

编译时，带上-funwind-tables，可以去除该段

-fno-asynchronous-unwind-tables

.eh_frame_hdr	SHT_PROGBITS	 	
c++异常处理相关的内容

 

包含了对.eh_frame的补充信息

① 一个指针指向.eh_frame包含的数据起始地址
② 指向.eh_frame记录的指针的二分查找表

.gcc_except_table	SHT_PROGBITS	 	try catch异常处理相关的信息：如异常时的对象清理逻辑
.jcr	 	 	Java类注册信息
.gnu.version	 	 	
符号版本相关

 

所有动态符号的版本信息，它和.dynsym是一一对应的

为0表示内部定义的local的符号，1表示内部定义的global符号

其他的值则来自于.gnu_version_d的Index和.gnu_version_r的Version，前者表示导出的符号版本信息，后者表示导入的符号版本信息

.gnu.version_d	 	 	
符号版本相关

 

版本定义信息

.gnu.version_r	 	 	
符号版本相关

.debug_str

.debug_loc

.debug_abbrev

.debug_info

.debug_ranges

.debug_macinfo

.debug_line

.debug_aranges

SHT_PROGBITS	 	
调试信息

 

ELF采用[DWARF](https://en.wikipedia.org/wiki/DWARF)（Debug With Arbitrary Record Format）的标准调试信息格式来存放调试信息

.symtab	SHT_SYMTAB	如果有其他装载的段用到该段，则有SHF_ALLOC标志位	
符号表（Symbol Table）

保存链接时所需要的符号信息

.strtab	SHT_STRTAB	如果有其他装载的段用到该段，则有SHF_ALLOC标志位	
字符串表（String Table）

通常是符号表里的符号名所需要的字符串

 

注：目标中间文件（又称可重定位文件，*.o）也存在该段