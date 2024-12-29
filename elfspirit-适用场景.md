此案例使用感染`.plt.got`的方式实现函数劫持，与之前讨论的情况不同，我们的目标是实现hook，即将一个可执行程序引用的外部函数，替换为自己的函数。
这里需要考虑两点：
- 编写与位置无关、无需依赖libc的函数
- 在不反编译的情况下，直接替换需要hook的函数

工具的`hook`模块允许我们通过感染`.plt.got`节，实现函数`hook`。案例参考了LIEF提供的例子，用我们自己的方法实现`hook`
```c
// flag{YoU_goT_the_FlaG1216}
char password[] = "\x66\x6c\x61\x67\x7b\x59\x6f\x55\x5f\x67\x6f\x54\x5f\x74\x68\x65\x5f\x46\x6c\x61\x47\x31\x32\x31\x36\x7d";

int check(char* input) {
  for (int i = 0; i < sizeof(password) - 1; ++i) {
    password[i] ^= 0x0;
  }
  return memcmp(password, input, sizeof(password) - 1);
}

int main(int argc, char **argv) {
    if (argc != 2) {
        printf("Usage: %s <password>\n", argv[0]);
        return EXIT_FAILURE;
    }

    if (strlen(argv[1]) == (sizeof(password) - 1) && check(argv[1]) == 0) {
        printf("You got it !!\n");
        return EXIT_SUCCESS;
    }

    printf("Wrong\n");
    return EXIT_FAILURE;
}
```

当我们输入正确密码，程序才能打印Flag。

## 编写独立函数

我们需要自己实现一个`my_memcmp`，替换`my_memcmp`。类似于写shellocde，可以手写汇编，也可以通过内联汇编实现，例如
```c
#include "arch/x86_64/syscall.c"
#define stdout 1

int my_memcmp(const void* lhs, const void* rhs, int n) {
    const char msg[] = "Hook add\n";
    _write(stdout, msg, sizeof(msg));
    _write(stdout, (const char*)lhs, n);
    _write(stdout, "\n", 2);
    _write(stdout, (const char*)rhs, n);
    _write(stdout, "\n", 2);
    return 0;
}
```

这里需要考虑将代码编译为与地址无关、并且不使用`libc`，因此需要自己实现一些库函数。编译参数如下
```shell
gcc -nostdlib -nodefaultlibs -fPIC -Wl,-shared myfunc.c -o myfunc.bin
```

## 替换符号地址
`elfspirit`提供了直接hook的接口
- `-s`：需要替换的函数
- `-f`：自己实现的函数二进制
- `-o`：自己实现的函数在二进制中的偏移，即要跳转的地址，在`myfunc.bin`中的偏移

```shell
jerry@jerry-virtual-machine:~/elfspirit/examples/02_hook_got_plt$ elfspirit hook -s memcmp -f myfunc.bin -o 0x1040 crackme.bin
[*] program header table is not at the end of the file
[*] move program header table
[*] move the phdr: 6280
[*] get the phdr load index: 13
[*] add a phdr
[*] add segment successfully: [14]
4->7
[*] memcmp offset: 0x3030, new value: 0x9ff8
```

替换后的效果如下
```
jerry@jerry-virtual-machine:~/elfspirit/examples/02_hook_got_plt$ ./crackme.bin aaaaaaaaaaaaaaaaaaaaaaaaaa
Hook add
flag{YoU_goT_the_FlaG1216}
aaaaaaaaaaaaaaaaaaaaaaaaaa
You got it !!
```
