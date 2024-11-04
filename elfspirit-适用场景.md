## 简介
`elfspirit` 是一个针对 Linux 二进制提供多种修复功能的工具，既可以像 `readelf` 那样对 ELF 文件进行静态分析，也可以实现 `LIEF` 的部分功能，如果你想更加深层次的理解 ELF，`elfspirit` 提供的功能有限，推荐 [LIEF](https://github.com/lief-project/LIEF)。一个工具最重要的是提供差异化能力，`elfspirit` 也不例外，也会有一些特色，适用场景如下

## 适用场景

### 场景 1 - 裸机程序添加 ELF 头

在很多 IoT 设备上，固件并不是原始格式的ELF，删去了头部和调试信息；也有一部分固件就是单纯的裸机程序，二进制可以直接运行在嵌入式设备上。这两种场景下，使用IDA是没有办法直接反汇编的。`elfspirit` 提供了 API。

在已知加载地址和架构的前提下，为原始固件添加一定的头部信息。

```shell
$ elfspirit addelfinfo -a arm -m 32 -e little -b 0x18308000 ~/Documents/app.bin
```

这时，可以使用IDA直接进行反编译。

![1](https://user-images.githubusercontent.com/25031216/208839471-0a91e07e-c05c-42ee-90a1-d5f9e1c56260.png)

当然也可以连接固件琐碎的各个段，将其合入为一个ELF文件。

```shell
$ elfspirit joinelf -a arm -m 32 -e big -c ./configure/bininfo.json ~/Documents/app.bin
```

### 场景 2 - ELF 静态分析

`elfspirit`  当然也有类似于 `readelf` 的功能，可以解析 ELF 文件各个字段。

```shell
$ elfspirit parse -A hello_x86
```

### 场景 3 - 修改 ELF

`elfspirit` 允许为 ELF 添加或者删除节、段，当我写好一些基本功能时，我发现已有开源项目可以更好的做到这一点，即 [LIEF](https://github.com/lief-project/LIEF)，不过没关系，我们仍然可以使用 `elfspirit`，因为其体积小，用法如下，例如删除一个节。

```shell
$ elfspirit delsec -n .eh_frame_hdr hello
```

### 场景 4 - 静态注入

这种场景就是我们在看雪论坛上所说的，可以静态注入一些字段，使其加载恶意 so。

```shell
$ ./elfspirit injectso -n .eh_frame -f libdemo_x32.so -c offset.json -v 2.31 ./testcase/hello_x86
 [+] architecture: x86
 [+] .eh_frame  offset: 0x2060  viraddr: 0x2060
 [+] .eh_frame: U����(�E�libd�E�emo_�E�x32.�E�so
 [+] entry point address: 0x1090 -> 0x2060
 [+] LOAD offset: 0x2000        vaddr: 0x2000
 [+] LOAD flag: 0x4 -> 0x5
 [+] create ./testcase/hello_x86_new
```

### 场景 5 - 提取二进制并打印

你可以使用 dd 命令实现二进制文件的截取，但也可以使用 `elfspirit` 直接提取某个特定的节，或者是按照偏移地址和大小的方式提取。与 `dd` 不同的是，我们还可以直接打印 C 字符串，方便提取 shellcode。

直接提取节
```shell
tom@virtualmachine1:~/Tools$ elfspirit extract -n .text test
\xf3\x0f\x1e\xfa\x31\xed\x49\x89\xd1\x5e\x48\x89...
write to /tmp/elfspirt_out.bin
```

按照偏移提取
```shell
tom@virtualmachine1:~/Tools$ elfspirit extract -o 0x3000 -z 0x10 test
\xf3\x0f\x1e\xfa\x31\xed\x49\x89\xd1\x5e\x48\x89...
write to /tmp/elfspirt_out.bin
```

### 场景 6 - 修改节信息

你可以使用 010 这样强大的二进制编辑器实现 ELF 文件修改，但也可以使用 `elfspirit` 轻松编辑节信息，目前只提供了节的权限位修改，（默认也会修改对应的段的权限位），但是预留了很多接口，如果有需要，未来可以实现任意字节的修改。

```shell
# 将目标二进制的 `.data` 节赋予可执行权限
elfspirit mod_sec_flags -n .data -m 7 ./testcase/hello_x86
```

### 场景 7 - 自由的修改ELF任意字节

就像主页描述的那样。




















































