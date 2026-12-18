---
type: permanent
subtype: comparison
source: web
status: 🟢成熟
created: 2026-12-07
updated: 2026-12-14
tags: [Linux, Windows, GCC, MSVC, ELF, 静态链接, 动态链接]
domain: [计算机系统, 系统编程]
compared-entities: ["目标文件 (.o / .obj)", "静态库 (.a / .lib)", "共享库 (.so / .dll)", "导入库 (.lib)"]
comparison-type: mixed
related-concepts: [符号解析, 应用二进制接口]
source-literature: [自学气象人 2023, GCC 手册, GNU Binutils 手册, Linux man-pages, Microsoft Learn]
---

# Linux 与 Windows 的编译链接：目标文件、静态库与动态库

> [!summary] 快速回顾
> - **`.o` 直接嵌入**。一个已编译的二进制模块（可重定位目标文件）。你指定哪些模块参与链接，链接器将相应实现写入可执行文件。
> - **`.a` 按需嵌入**。一个或多个 `.o` 组成的静态库。链接器按需抽取其中的 `.o`，将选中的实现写入可执行文件。
> - **`.so` 动态依赖**。实现保留在独立的共享库中，可执行文件记录对它的依赖，运行时由动态加载器加载。
>
> `.so` 的实现可以独立更新，但仍须与调用方保持二进制接口（ABI）兼容。满足这一条件时，替换共享库后通常只需重启程序，无需重新链接。
>
> **Windows（MSVC）** 下，`.obj` 对应 `.o`，`.dll` 对应 `.so`。看到 `.lib` 要先分清它是包含实现的**静态库**，还是指向 DLL 中实现的**导入库**。

## 1. Linux 下的三种链接方式

以一个简单的整数运算库 `libcalc` 为例。`mul.c` 实现乘法 `mul()`，`add.c` 实现加法 `add()`，两个函数都在 `calc.h` 中声明。主程序 `main.c` 只调用 `mul(6, 7)`，计算 6 × 7。三种方式都能用**同一份 `main.o`** 生成可执行程序，区别在于**链接器怎样选入目标文件**，以及**运行时从哪里取得 `mul()` 的实现**。

三种方式共用相同的函数声明、调用代码和编译步骤。编译器根据头文件中的 `unsigned mul(unsigned x, unsigned y);` 生成调用指令，得到的 `main.o` 中仍有一个待解析的符号 `mul`。三种方式都要在**生成可执行文件时**向链接器提供能满足这次引用的定义。即使选择共享库，构建时也要能找到它。

下面先以 Linux ELF、GCC、GNU ld 和 glibc 为例，讨论普通的外部函数调用。表中只追踪 `mul()` 这一项依赖。

| 比较维度 | 直接链接目标文件 `.o` | 链接静态库 `.a` | 链接共享库 `.so` |
| --- | --- | --- | --- |
| 交给链接器的文件 | 单个可重定位目标文件 | 包含一个或多个 `.o` 的归档 | 已经链接生成、可供加载的共享对象 |
| 典型链接命令 | `gcc main.o mul.o -o app` | `gcc main.o ./libcalc.a -o app` | `gcc main.o -L. -lcalc -o app`，假设当前目录有可用的 `libcalc.so` |
| 如何选取实现 | 显式列出的每个 `.o` 都参与链接 | 默认按未解析的符号抽取成员，单位是一个 `.o` | 使用共享库导出的动态符号，记录所需的库名 |
| `mul()` 的机器码在哪里 | 可执行文件内 | 可执行文件内 | 共享库内 |
| 部署时还要带什么 | 无需分发 `mul.o` | 无需分发 `libcalc.a` | 运行环境须能找到兼容的共享库 |
| 只改函数实现，怎样让应用用上新版 | 重新编译 `mul.o`，重新链接应用 | 重新编译并更新归档，重新链接应用 | 重建并部署兼容的共享库，重新启动应用通常即可 |
| 何时选用 | 一个项目内，参与构建的模块明确 | 多个程序复用一组模块，各自只需其中一部分，且希望简化部署 | 多个应用共用同一份实现，或希望独立更新库 |

一次链接可以同时用上三者。例如 `gcc main.o mesh.o ./libsolver.a -L./lib -lreport -o solve` 直接使用网格模块，从静态库抽取求解模块，并在 `-lreport` 选中共享库时动态链接报告模块。**静态链接某个库和整个程序完全静态链接是两件事。** 即使用 `.o` 或 `.a` 提供了 `mul()`，程序中的 `printf()` 通常仍由共享的 C 标准库提供。[GCC 链接选项](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html) · [GNU ld 输入文件与库搜索规则](https://sourceware.org/binutils/docs/ld/Options.html)

## 2. 目标文件与静态库的链接机制

**直接链接 `.o` 时，你列出要用的模块。链接 `.a` 时，你给出一组候选模块，链接器根据还缺哪些符号来选。** 两者都把选中模块的实现链接进程序。差别发生在选取模块这一步。

### 2.1 目标文件、归档与符号索引

`gcc -c mul.c` 通常生成一个可重定位目标文件 `mul.o`。它可以包含多个函数的机器码、数据、符号表和重定位信息。符号表说明这个文件定义了哪些名字、还引用了哪些外部名字，重定位信息则告诉链接器哪些位置需要根据符号的最终地址进行修正。[ELF 文件格式与重定位](https://man7.org/linux/man-pages/man5/elf.5.html)

`ar rcs libcalc.a mul.o add.o` 把两个目标文件连同符号索引放进普通归档。两个成员仍然各自独立，索引记录哪个成员定义了哪个符号。归档时无需解决成员之间的函数调用关系。可以用下面两条命令分别查看成员和索引。[GNU ar 手册](https://sourceware.org/binutils/docs/binutils/ar.html) · [GNU nm 手册](https://sourceware.org/binutils/docs/binutils/nm.html)

```sh
ar t libcalc.a    # 列出成员 mul.o、add.o
nm -s libcalc.a   # 查看符号索引，例如 mul 位于 mul.o
```

### 2.2 例一：直接调用与按需抽取

如果 `libcalc.a` 只含一个 `mul.o`，而 `main.o` 恰好需要 `mul()`，那么这两条命令最终选中的目标文件相同。

```sh
gcc main.o mul.o       -o app_o
gcc main.o ./libcalc.a -o app_a
```

现在把 `add.o` 也放进 `libcalc.a`。假设 `mul()` 直接用 `x * y` 计算乘积，整个程序都用不到 `add()`。

| 给链接器的输入 | `mul.o` 的参与情况 | `add.o` 的参与情况 |
| --- | --- | --- |
| `main.o mul.o add.o` | 是，显式列出 | 是，显式列出 |
| `main.o ./libcalc.a`，归档含上述两个成员 | 是，用于解析 `mul` | 否，没有未解析的引用需要它 |

如果你已经知道只需要 `mul.o`，直接写 `gcc main.o mul.o -o app_o` 也能排除 `add.o`。当十几个程序各自用到同一组模块的不同子集时，使用 `.a` 的好处就很明显了。每个程序都可以写同一个库名，由链接器为它选出需要的成员。

### 2.3 例二：间接调用与归档内的依赖解析

为了观察间接依赖，把 `mul.c` 中的乘法改成重复加法。计算 `mul(6, 7)` 时，从 0 开始把 6 累加 7 次。此时调用关系为 `main() → mul() → add()`。

```c
#include "calc.h"

unsigned mul(unsigned x, unsigned y) {
    unsigned product = 0;
    for (unsigned i = 0; i < y; ++i) {
        product = add(product, x);
    }
    return product;
}
```

此时，直接链接 `main.o mul.o` 会报 `undefined reference to add`，必须再提供 `add.o` 或其他包含该定义的输入。若把更新后的 `mul.o` 和 `add.o` 一起归档，应用的链接命令仍可写成 `gcc main.o ./libcalc.a -o app_a`。只追踪这两个函数，GNU ld 的处理过程如下。

| 链接步骤 | 尚缺的定义 | 下一步 |
| --- | --- | --- |
| 读入 `main.o` | `mul` | 查归档索引，抽取 `mul.o` |
| 读入 `mul.o` | `add` | 在同一个归档中继续抽取 `add.o` |
| 读入 `add.o` | 两个定义都已找到 | 两个成员都参与最终链接 |

所以，**按需抽取也包括间接调用所需的成员**。即使 `main.c` 从未写过 `add()`，它的实现也会进入这个程序。[GNU ar 的符号索引](https://sourceware.org/binutils/docs/binutils/ar.html) · [GNU ld 的归档处理规则](https://sourceware.org/binutils/docs/ld/Options.html)

### 2.4 归档成员的选取与未使用节的回收

如果将 `add()` 和 `mul()` 写进同一个 `mul.o`，抽取这个成员时就会把两个函数一起带入链接过程。**抽取归档成员**和**删除未使用的代码段**是两步独立的操作。GNU ld 的 `--whole-archive` 可以强制选入全部成员，`--gc-sections` 则可以在链接时丢弃未使用的输入节。因此，仅凭扩展名无法判断哪个可执行文件更小。[GNU ar 的归档与符号索引](https://sourceware.org/binutils/docs/binutils/ar.html) · [GNU ld 的归档抽取与节回收](https://sourceware.org/binutils/docs/ld/Options.html)

### 2.5 静态库在链接命令中的顺序

回到例一，`mul()` 直接相乘，无需调用 `add()`。`gcc mul.o main.o -o app_o` 和交换顺序后的命令都能工作，因为显式列出的两个目标文件都会参与链接。

换成 `gcc ./libcalc.a main.o -o app_a`，GNU ld 扫描归档时还没遇到对 `mul` 的引用，就会跳过该成员。等读到 `main.o`，链接器通常不会回头搜索之前的归档，于是报 `undefined reference to mul`。这与例二并不矛盾。例二的依赖在处理同一个归档期间就已出现，这里的依赖直到处理后面的 `main.o` 才出现。将调用方 `main.o` 放在归档前面即可。[GNU ld 的输入顺序规则](https://sourceware.org/binutils/docs/ld/Options.html)

## 3. libcalc 的三种构建方式与结果验证

### 3.1 示例源文件

下面使用例一的乘法实现。在空目录中将四段代码按注释分别保存。通过检查程序中是否有 `add()`，可以观察链接器如何处理未被调用的模块。

```c
/* calc.h */
unsigned add(unsigned x, unsigned y);
unsigned mul(unsigned x, unsigned y);

/* main.c */
#include <stdio.h>
#include "calc.h"
int main(void) {
    printf("%u\n", mul(6, 7));
    return 0;
}

/* mul.c */
#include "calc.h"
unsigned mul(unsigned x, unsigned y) { return x * y; }

/* add.c */
#include "calc.h"
unsigned add(unsigned x, unsigned y) { return x + y; }
```

### 3.2 编译与链接命令

先编译一次。为让同一组目标文件也能用于构建共享库，编译两个实现文件时统一加上 `-fPIC`，生成位置无关代码。

```sh
gcc -c main.c
gcc -fPIC -c mul.c add.c

# 1. 直接列出两个目标文件
gcc main.o mul.o add.o -o app_o

# 2. 将两个目标文件归档，显式指定 .a
ar rcs libcalc.a mul.o add.o
gcc main.o ./libcalc.a -o app_a

# 3. 将两个目标文件链接成共享库，再让应用链接它
gcc -shared -Wl,-soname,libcalc.so.1 -o libcalc.so.1 mul.o add.o
ln -s libcalc.so.1 libcalc.so
gcc main.o -L. -lcalc -Wl,--enable-new-dtags,-rpath,'$ORIGIN' -o app_so

./app_o
./app_a
./app_so
```

### 3.3 符号表与动态依赖检查

三个程序的预期输出都是 `42`。要看出它们的区别，可以用 `nm` 检查函数定义，用 `readelf` 检查动态依赖。下表给出普通 GNU 工具链下的预期结果，假设保留符号表，未启用链接时优化或未使用节回收。[GNU nm 符号类型](https://sourceware.org/binutils/docs/binutils/nm.html) · [GNU readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)

| 检查命令 | 预期观察 | 结果解读 |
| --- | --- | --- |
| `nm main.o` | `U mul` | 调用方引用了函数，定义在别处 |
| `nm app_o` | `T mul` 和 `T add` | 两个显式列出的目标文件都带入了函数定义 |
| `nm app_a` | 有 `T mul`，没有 `add` | 归档中只抽取了 `mul.o` |
| `nm -D app_so` 与 `nm -D libcalc.so.1` | 程序中为 `U mul`，库中为 `T mul` | 程序保留动态引用，函数定义在共享库中 |
| `readelf -d app_o app_a app_so` | 只有 `app_so` 的 `NEEDED` 列表含 `libcalc.so.1` | 三者中只有它在运行时依赖这份共享库 |

### 3.4 替换共享库后的运行结果

还可以用例二的重复加法替换 `mul.c` 中的实现，并在函数开头加一行 `puts("mul via add");`，同时在文件顶部加入 `#include <stdio.h>`。只重新编译 `mul.o` 并用它和 `add.o` 重建 `libcalc.so.1`，再运行三个程序。预期三个程序仍然都算出 `42`，只有 `app_so` 会额外打印 `mul via add`。这行输出说明它在启动时加载了新版共享库。

## 4. Linux 链接阶段的库搜索与选择

### 4.1 -L、LIBRARY_PATH 与 LD_LIBRARY_PATH 的作用范围

`gcc -c main.c` 只生成 `main.o`，这一步用 `-I` 指定头文件目录即可。等到用 `gcc main.o -L. -lcalc -o app` 生成可执行文件时，链接器才需要按 `-lcalc` 找库。若选中前面构建的共享库，程序启动时还要按 `libcalc.so.1` 这个名字再找一次。

| 设置 | 使用者与生效阶段 | 对 `libcalc` 的作用 |
| --- | --- | --- |
| `-L./lib` | 本次链接命令中的参数，由链接器使用 | 在 `./lib` 中查找 `-lcalc` 对应的 `.so` 或 `.a` |
| `LIBRARY_PATH` | GCC 读取的环境变量 | 为链接时的 `-lcalc` 补充目录，适用于共享库和静态库，优先级低于显式 `-L` |
| `LD_LIBRARY_PATH` | 主要由 glibc 动态加载器在程序启动时读取 | 在指定目录查找 `libcalc.so.1` 等共享库，无法用 `libcalc.a` 满足这项依赖 |

### 4.2 链接时的目录搜索顺序与间接依赖

通过本机 GCC 驱动 GNU ld 链接时，对命令行直接指定的 `-lcalc`，常规搜索顺序为 **显式 `-L` 目录 → `LIBRARY_PATH` 目录 → 工具链默认目录**。多个 `-L` 按命令行顺序查找，Linux 上的 `LIBRARY_PATH` 用冒号分隔目录。[GCC 环境变量](https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html) · [GNU ld 的库搜索规则](https://sourceware.org/binutils/docs/ld/Options.html)

```sh
LIBRARY_PATH=/opt/lib3:/opt/lib4 gcc main.o -L/opt/lib1 -L/opt/lib2 -lcalc -o app
```

这条命令依次查找 `/opt/lib1`、`/opt/lib2`、`/opt/lib3`、`/opt/lib4`，再查工具链配置的默认目录。具体目录随目标架构和安装配置而变。前缀赋值只对这次命令生效。若直接写 `./libcalc.a`，链接器就按给定路径打开文件。

**间接依赖另有规则。** 假设 `app` 直接链接 `libcalc.so`，而后者又依赖 `libhelper.so.1`。构建 `app` 时，本机 GNU ld 为定位这个间接依赖，会优先考虑 `-rpath-link`、`-rpath` 指定的目录，也可能使用 `LD_LIBRARY_PATH`。这套规则不适用于命令行直接指定的 `-lcalc`。[GNU ld 的 `-rpath-link` 说明](https://sourceware.org/binutils/docs/ld/Options.html)

### 4.3 同名静态库与共享库的选择优先级

**先看目录顺序，再看同一目录内的库类型。** 在 Linux ELF 的默认动态链接模式下，`gcc main.o -L. -lcalc -o app` 会让 GNU ld 在当前目录先找 `libcalc.so`，再找 `libcalc.a`。两者都可用时，选中 `libcalc.so`。[GNU ld 的 `-l` 和 `-L` 选项](https://sourceware.org/binutils/docs/ld/Options.html)

如果有多个 `-L`，链接器按命令行中的目录顺序查找。假设 `./A` 只有 `libcalc.a`，`./B` 只有 `libcalc.so`，且两个文件都适用于当前平台。

| 链接命令 | 选中的文件 | 原因 |
| --- | --- | --- |
| `gcc main.o -L./A -L./B -lcalc -o app` | `./A/libcalc.a` | 在 A 中先找 `.so`，再找到 `.a`，搜索到此结束 |
| `gcc main.o -L./B -L./A -lcalc -o app` | `./B/libcalc.so` | 在 B 中就找到了 `.so` |

### 4.4 指定库文件与切换链接模式

回到前面两个库都在当前目录的示例。下面每行都是独立的链接命令。共享库示例把 `$ORIGIN` 写入运行时搜索路径，方便直接运行同目录下的程序。

| 选择方式 | 指定静态库 | 指定共享库 |
| --- | --- | --- |
| 给出文件路径，固定目录和文件名 | `gcc main.o ./libcalc.a -o app_a` | `gcc main.o ./libcalc.so -Wl,-rpath,'$ORIGIN' -o app_so` |
| 用 GNU ld 的 `-l:` 固定文件名，沿库搜索路径查找 | `gcc main.o -L. -l:libcalc.a -o app_a` | `gcc main.o -L. -l:libcalc.so -Wl,-rpath,'$ORIGIN' -o app_so` |

`-l:libcalc.so` 要求文件名精确匹配。若目录中只有 `libcalc.so.1`，也可以直接写 `-l:libcalc.so.1`。指定的文件找不到时，链接器会报错，不会改选 `.a`。

第三种方式适合混合链接。下面只对 `-lcalc` 启用静态库搜索，后面的库恢复默认选择规则。

```sh
gcc main.o -L. -Wl,-Bstatic -lcalc -Wl,-Bdynamic -o app_a
```

`-Wl,` 让 GCC 把后面的选项传给链接器。`-Bstatic` 让后续的 `-l` 只搜索静态库，`-Bdynamic` 恢复优先搜索共享库的模式，仍允许选中静态库。若必须使用共享库，选上表中的路径或精确文件名。GCC 的 `-static` 则要求整个程序静态链接，其他依赖也要有可用的静态版本。[GNU ld 的搜索模式](https://sourceware.org/binutils/docs/ld/Options.html) · [GCC 链接选项](https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html)

### 4.5 链接输入与运行时依赖的核对

```sh
gcc main.o -L. -lcalc -Wl,-t -Wl,-rpath,'$ORIGIN' -o app
readelf -d app | grep NEEDED
```

第一条命令让链接器打印处理过的输入文件，在输出中查找 `libcalc` 就能看到选中的路径。第二条命令查看可执行文件记录的直接动态依赖。按前面的示例，链接时看到的是 `./libcalc.so`，运行时依赖名是 `libcalc.so.1`，它来自共享库内部的 SONAME。仅凭 `NEEDED` 中没有这项依赖，无法区分直接链接 `mul.o` 和从 `libcalc.a` 抽取 `mul.o`。[GNU ld 的 `-t` 与 SONAME](https://sourceware.org/binutils/docs/ld/Options.html) · [GNU readelf 手册](https://sourceware.org/binutils/docs/binutils/readelf.html)

## 5. Linux 运行时加载与故障排查

### 5.1 glibc 加载器的共享库搜索顺序

`-L` 和 `LIBRARY_PATH` 都不会自动写入可执行文件。启动程序时，glibc 加载器读取 ELF 动态段中的 `DT_NEEDED`。若依赖名含有 `/`，就按给定路径加载。对于 `libcalc.so.1` 这样**不含斜杠的直接依赖名**，普通程序按以下顺序查找。[ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)

| 顺序 | 查找位置 | 生效条件或来源 |
| --- | --- | --- |
| 1 | `DT_RPATH` | 旧式运行路径，仅在程序没有 `DT_RUNPATH` 时使用 |
| 2 | `LD_LIBRARY_PATH` | 启动程序时传入的环境变量，安全执行模式下忽略 |
| 3 | `DT_RUNPATH` | 链接时写入的运行路径，只用于当前对象的直接依赖 |
| 4 | `/etc/ld.so.cache` | `ldconfig` 根据 `/etc/ld.so.conf` 和系统受信目录等生成的缓存 |
| 5 | 系统默认目录 | 通常为 `/lib`、`/usr/lib`，部分架构使用 `/lib64`、`/usr/lib64` |

前面的 `app_so` 写入了 `RUNPATH=$ORIGIN`。如果启动时另设 `LD_LIBRARY_PATH=/opt/test ./app_so`，加载器会先在 `/opt/test` 找 `libcalc.so.1`，然后才查 `app_so` 所在目录。若 `libcalc.so.1` 还依赖 `libhelper.so.1`，主程序的 `RUNPATH` 不会自动传到下一层，需检查 `libcalc.so.1` 自己的运行路径和其他可用搜索目录。[ld.so(8) 的搜索顺序与路径展开](https://man7.org/linux/man-pages/man8/ld.so.8.html) · [ldconfig(8) 的缓存生成规则](https://man7.org/linux/man-pages/man8/ldconfig.8.html)

### 5.2 共享库部署与运行路径配置

**如果程序已经构建成功，启动时才报找不到库，先查共享库依赖。** 如果是执行 `gcc` 生成程序时出错，`.o`、`.a` 和 `.so` 都可能缺失。共享库多了一次运行时查找，因此即使在开发机上链接成功，换到另一台机器也可能启动失败。[ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)

例如，只把上面的三个可执行文件复制到一个新目录，假设系统库齐全，且其他搜索路径里没有 `libcalc.so.1`。此时 `app_o` 和 `app_a` 都能运行，因为 `mul()` 已经在程序里。`app_so` 会缺少 `libcalc.so.1`。将这个文件放到新目录里的 `app_so` 旁边就能满足示例的运行时依赖。若 `app_a` 报缺少 `libc.so.6`，则应检查它对 C 标准库的动态依赖。

前面的示例用 `-Wl,--enable-new-dtags,-rpath,'$ORIGIN'` 把可执行文件所在目录写成相对运行路径。单引号让 shell 保留字面量 `$ORIGIN`，由加载器在启动时展开。如果改成只用 `gcc main.o -L. -lcalc -o app_so` 链接，程序就可能在启动时找不到同目录的库。此时可在示例目录执行 `LD_LIBRARY_PATH="$PWD" ./app_so`，为这一次运行指定库目录。[ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)

### 5.3 常见报错与排查方法

| 遇到的问题 | 对应阶段和检查项 |
| --- | --- |
| `calc.h: No such file or directory` | 三种方式都可能遇到。预处理时用 `-I` 添加头文件目录。 |
| `cannot find mul.o` 或 `cannot find ./libcalc.a` | 链接时找不到显式指定的输入文件。检查文件是否已生成、相对路径从哪个工作目录算起。 |
| `cannot find -lcalc` | 链接器按库名搜索时没找到可用候选。检查 `-L` 目录里是否有 `libcalc.so` 或 `libcalc.a`。只有 `libcalc.so.1` 时，默认的 `-lcalc` 也可能失败。GCC 还会使用 `LIBRARY_PATH`，显式 `-L` 优先。 |
| `undefined reference to mul` | 链接器缺少符号定义。即使库文件存在，也要检查是否遗漏 `.o`、归档顺序是否正确、共享库是否导出了所需符号。 |
| `libcalc.so.1: cannot open shared object file` | 启动时检查共享库是否部署到位，用 `readelf -d app_so` 核对 `NEEDED` 与 `RUNPATH`。 |

## 6. Windows 与 Linux 的编译链接机制对照

### 6.1 链接输入与运行时依赖

两边都先把源文件编译成目标文件，再由链接器解析外部符号，生成可执行文件。主要差别出现在动态链接这一步。Linux 通常直接用共享库参与链接，Windows 的 MSVC 工具链通常用导入库完成链接，启动时再由系统加载 DLL。下表沿用 `main()` 调用 `mul()` 的例子，只比较计算模块的依赖。[Microsoft Learn：目标文件](https://learn.microsoft.com/en-us/cpp/build/reference/dot-obj-files-as-linker-input?view=msvc-170) · [将可执行文件链接到 DLL](https://learn.microsoft.com/en-us/cpp/build/linking-an-executable-to-a-dll?view=msvc-170)

| 构建方式 | Linux 链接输入（GCC） | Windows 链接输入（MSVC） | 运行时 `mul()` 的实现位置 |
| --- | --- | --- | --- |
| 直接链接目标文件 | `main.o + mul.o` | `main.obj + mul.obj` | 两边都在可执行文件内 |
| 静态链接 | `main.o + libcalc.a` | `main.obj + calc.lib`（静态库） | 两边都在可执行文件内 |
| 动态链接（常规隐式加载） | `main.o + libcalc.so` | `main.obj + calc.lib`（导入库） | Linux 加载 `libcalc.so.1`，Windows 加载 `calc.dll` |

### 6.2 Windows 下的两种 .lib 文件：静态库与导入库

假设两个项目都用 `cl main.obj calc.lib /Fe:app.exe` 生成程序。仅看这条命令和文件后缀，无法判断部署时是否需要 `calc.dll`。要看链接器从 `calc.lib` 中取到了什么。[Microsoft Learn：两种 .lib 文件](https://learn.microsoft.com/en-us/cpp/build/reference/dot-lib-files-as-linker-input?view=msvc-170)

| 对比维度 | 静态库（static library） | 导入库（import library） |
| --- | --- | --- |
| `calc.lib` 里有什么 | 包含 `mul()`、`add()` 实现的目标文件，如 `mul.obj`、`add.obj` | 描述 `calc.dll` 及其导出符号的导入信息，实际算法在 DLL 中 |
| 链接器怎样处理 `mul()` | 按需抽取 `mul.obj`，将实现链接进 `app.exe` | 在 `app.exe` 中记录需要从 `calc.dll` 导入的函数 |
| 部署时要带什么 | 对这项功能，`app.exe` 已包含所需实现 | 运行环境要能找到兼容的 `calc.dll`，通常可将它放在 `app.exe` 旁边 |
| 修改乘法算法后 | 更新静态库并重新链接 `app.exe` | 保持导出接口和 ABI 兼容时，通常可替换 DLL 后重启程序 |

例如，一个 SDK 同时提供 `include/calc.h`、`lib/calc.lib` 和 `bin/calc.dll` 时，典型用法是编译时读取头文件，链接时使用导入库，运行时加载 DLL。两种 `.lib` 都无需随程序分发给最终用户。若程序显式调用 `LoadLibrary` 和 `GetProcAddress` 加载 DLL 并查找函数，也可以省去该 DLL 的导入库。[Microsoft Learn：隐式与显式链接](https://learn.microsoft.com/en-us/cpp/build/linking-an-executable-to-a-dll?view=msvc-170)

### 6.3 GCC 与 MSVC 的工具、参数和搜索路径

| 用途 | Linux（GCC / GNU Binutils） | Windows（MSVC） |
| --- | --- | --- |
| 编译、链接、归档 | `gcc` 或 `g++`、`ld`、`ar` | `cl.exe`、`link.exe`、`lib.exe` |
| 只编译，生成目标文件 | `gcc -c mul.c` → `mul.o` | `cl /c mul.c` → `mul.obj` |
| 添加头文件目录 | `-I./include` | `/I.\include` |
| 指定库文件和搜索目录 | `-L./lib -lcalc` | `calc.lib /LIBPATH:.\lib`（传给 LINK） |
| 补充链接时的库目录 | `LIBRARY_PATH` | `LIB` |
| 生成共享库或 DLL | `gcc -shared` | `cl /LD`，供调用方使用的函数需导出 |
| 查看可执行文件的直接动态依赖 | `readelf -d app`，看 `NEEDED` | `dumpbin /DEPENDENTS app.exe` |

### 6.4 Windows 的 DLL 搜索与依赖检查

MSVC 的链接器按顺序搜索 `/LIBPATH` 指定的目录，再搜索环境变量 `LIB` 中的目录。运行时，普通未打包的 Windows 桌面程序会按 DLL 搜索规则查找依赖，通常先查应用程序所在目录，再查系统目录等位置，之后才查 `PATH`。因此 `PATH` 只在部分用途上对应 Linux 的 `LD_LIBRARY_PATH`，两者的优先级不同。[MSVC 的 /LIBPATH](https://learn.microsoft.com/en-us/cpp/build/reference/libpath-additional-libpath?view=msvc-170) · [Windows DLL 搜索顺序](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order)

在 Visual Studio 开发者命令提示符中运行 `dumpbin /DEPENDENTS app.exe`。如果列表中有 `calc.dll`，说明程序直接从它导入符号。这个命令检查的是生成物的直接依赖，无法据此排除其他 DLL 间接依赖或程序运行中显式加载的库。[DUMPBIN /DEPENDENTS](https://learn.microsoft.com/en-us/cpp/build/reference/dependents?view=msvc-170)

## 7. 知识关联与参考资料

### 7.1 相关概念

- [[符号解析]]可以解释同一个 `U mul` 为什么在直接链接和归档链接后变成了 `T mul`，而在动态链接后仍可出现在程序的动态符号表中。
- [[应用二进制接口]]（ABI）决定了旧程序能否继续调用新版共享库。独立升级库时，需要保持调用约定和相关数据布局兼容。

### 7.2 示例来源与参考文档

- 原文用 `libmyhello` 演示如何构建库。本文另设 `libcalc` 示例，用乘法和加法的调用关系说明归档成员的选取。
- 原始材料由 Vincent乐 提供，自学气象人发布。页面标注原始发表日期为 2022-12-22，腾讯云开发者社区发布于 2023-01-13。[《【一站式解惑】Linux中.a、.so和.o文件以及-I，-L，LIBRARY_PATH，LD_LIBRARY_PATH等》](https://cloud.tencent.com/developer/article/2209440)
- GCC 手册说明了预处理和链接阶段分别使用的搜索路径，以及命令行选项与环境变量的优先级。[目录搜索选项](https://gcc.gnu.org/onlinedocs/gcc/Directory-Options.html) · [环境变量](https://gcc.gnu.org/onlinedocs/gcc/Environment-Variables.html)
