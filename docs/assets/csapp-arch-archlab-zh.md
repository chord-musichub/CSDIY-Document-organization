# CS:APP Architecture Lab

此文依照原文机翻,其中部分内容是面向本校学生而写,自学的各位可以不管只看必要说明即可

## 优化流水线处理器的性能

CS 349,2015 年夏季,原课程于 6 月 6 日布置本实验,截止时间为 6 月 21 日晚上 11:59,实验负责人为 Harry Bovik(bovik@cs.cmu.edu)

## 1. 实验简介

本实验将带你了解流水线 Y86-64 处理器的设计与实现,你将通过优化处理器和一个基准程序来提高运行性能,在保持基准程序行为不变的前提下,你可以改写它,也可以改进流水线处理器,或者同时修改两者,完成实验后,你将更清楚地理解代码和硬件如何共同影响程序的运行性能

实验分为三个部分,各自提交,Part A 要求编写几段简单的 Y86-64 程序,以熟悉相关工具,Part B 要求扩展 SEQ 模拟器,让它支持一条新指令,这两部分为核心任务 Part C 做准备,在 Part C 中,你将优化 Y86-64 基准程序和处理器设计

## 2. 实验安排

独立完成本实验,实验的补充说明与修订会发布在课程网页上

## 3. 获取并准备实验材料

1. 把 `archlab-handout.tar` 复制到你准备用来做实验的目录,该目录应有适当的访问权限
2. 运行 `tar xvf archlab-handout.tar`,解包得到 `README`,`Makefile`,`sim.tar`,`archlab.pdf` 和 `simguide.pdf`
3. 运行 `tar xvf sim.tar`,这一步会生成 `sim/`,其中包含你要使用的 Y86-64 工具,实验代码都在这个目录下编写
4. 进入 `sim/` 并构建工具

```bash
cd sim
make clean; make
```

## 4. Part A,编写 Y86-64 程序

在 `sim/misc/` 下完成本部分

编写并模拟运行下列三个 Y86-64 程序,每个程序的预期行为由 `examples.c` 中的示例 C 函数定义,请在每个程序开头的注释里写上姓名和学号,测试时,先用汇编器 YAS 汇编程序,再用指令集模拟器 YIS 运行

所有 Y86-64 函数都应遵循 x86-64 的函数参数传递,寄存器使用和栈使用约定,使用了被调用者需要保存的寄存器时,应在函数中保存它们的原值,并在返回前恢复

### `sum.ys`,迭代求链表元素之和

编写 `sum.ys`,用循环累加链表元素,程序先初始化栈,再调用函数,最后停机,你编写的 `sum_list` 应与图 1 中的同名 C 函数功能等价

用下面这个含三个元素的链表测试

```asm
# 链表示例
.align 8
ele1:
    .quad 0x00a
    .quad ele2
ele2:
    .quad 0x0b0
    .quad ele3
ele3:
    .quad 0xc00
    .quad 0
```

**图 1 Y86-64 实现对应的 C 函数(`sim/misc/examples.c`)**

```c
/* 链表节点 */
typedef struct ELE {
    long val;
    struct ELE *next;
} *list_ptr;

/* sum_list,求链表元素之和 */
long sum_list(list_ptr ls)
{
    long val = 0;
    while (ls) {
        val += ls->val;
        ls = ls->next;
    }
    return val;
}

/* rsum_list,sum_list 的递归版本 */
long rsum_list(list_ptr ls)
{
    if (!ls)
        return 0;
    else {
        long val = ls->val;
        long rest = rsum_list(ls->next);
        return val + rest;
    }
}

/* copy_block,把 src 复制到 dest,返回 src 的异或校验值 */
long copy_block(long *src, long *dest, long len)
{
    long result = 0;
    while (len > 0) {
        long val = *src++;
        *dest++ = val;
        result ^= val;
        len--;
    }
    return result;
}
```

### `rsum.ys`,递归求链表元素之和

编写 `rsum.ys`,用递归累加链表元素,整体结构与 `sum.ys` 类似,调用的函数改为图 1 所示的 `rsum_list`,沿用前面用于测试 `sum.ys` 的三元素链表

> **译注**,原文此处的 `list.ys` 指前面的 `sum.ys`

### `copy.ys`,把源内存块复制到目标内存块

编写 `copy.ys`,把一组 64 位字从源内存区域复制到与它不重叠的目标区域,并计算所有被复制字的按位异或(XOR)校验值

程序先建立栈帧,再调用 `copy_block`,最后停机,该函数应与图 1 中的同名 C 函数功能等价,使用下面各有三个元素的源和目标内存块测试

```asm
.align 8
# 源内存块
src:
    .quad 0x00a
    .quad 0x0b0
    .quad 0xc00

# 目标内存块
dest:
    .quad 0x111
    .quad 0x222
    .quad 0x333
```

## 5. Part B,为 SEQ 增加 `iaddq`

在 `sim/seq/` 下完成本部分

扩展顺序处理器 SEQ,使它支持 CS:APP 第 3 版习题 4.51 和 4.52 所述的 `iaddq` 指令,你需要修改 `seq-full.hcl`,该文件实现了教材中的 SEQ 控制逻辑,也声明了实现时会用到的常量

在 HCL 文件开头的注释里写明以下信息

- 你的姓名与学号
- 执行 `iaddq` 所需的计算步骤,参考教材图 4.18 中对 `irmovq` 和 `OPq` 的描述

### 构建并测试

1. 修改 `seq-full.hcl` 后,运行下面的命令构建 SEQ 模拟器 `ssim`,它会使用 `seq-full.hcl` 中指定的控制逻辑,也可以在 Makefile 中设置 `VERSION=full`,省去反复输入

   ```bash
   make VERSION=full
   ```

2. 先在终端(TTY)模式下用简单的 Y86-64 程序测试,下面的 `asumi.yo` 会测试 `iaddq`,`-t` 会将结果与指令集架构(ISA)模拟结果比较

   ```bash
   ./ssim -t ../y86-code/asumi.yo
   ```

   如果比较失败,可以进入图形界面(GUI)单步调试

   ```bash
   ./ssim -g ../y86-code/asumi.yo
   ```

3. 小程序通过后,运行 `../y86-code/` 下的基准测试,它会比较 `ssim` 和 ISA 模拟得到的处理器状态,这里的基准程序用于检查已有指令是否仍然正确,详情见 `../y86-code/README`

   ```bash
   (cd ../y86-code; make testssim)
   ```

4. 基准测试通过后,运行 `../ptest/` 中的回归测试,第一条命令运行原有指令的测试,第二条命令加入 `iaddq` 测试

   ```bash
   (cd ../ptest; make SIM=../seq/ssim)
   (cd ../ptest; make SIM=../seq/ssim TFLAGS=-i)
   ```

关于 SEQ 模拟器的更多用法,见 [simguide.pdf](./simguide.pdf)

## 6. Part C,优化 `ncopy` 和 PIPE

在 `sim/pipe/` 下完成本部分

图 2 的 `ncopy` 把长度为 `len` 的整数数组 `src` 复制到与它不重叠的 `dst`,并返回 `src` 中严格大于 0 的元素个数,图 3 给出了基准版本的 Y86-64 实现,`pipe-full.hcl` 包含流水线处理器 PIPE 的 HCL 控制逻辑,以及常量 `IIADDQ` 的声明

本部分通过修改 `ncopy.ys` 和 `pipe-full.hcl`,让 `ncopy.ys` 尽可能快地执行,提交这两个文件,并在各自的文件头注释里写上姓名,学号,以及你的修改思路,说明每个文件做了哪些修改,为什么这样改

**图 2 `ncopy` 的 C 实现(`sim/pipe/ncopy.c`)**

```c
/* 把 src 复制到 dst,并返回 src 中正整数的个数 */
word_t ncopy(word_t *src, word_t *dst, word_t len)
{
    word_t count = 0;
    word_t val;

    while (len > 0) {
        val = *src++;
        *dst++ = val;
        if (val > 0)
            count++;
        len--;
    }
    return count;
}
```

**图 3 `ncopy` 的基准 Y86-64 实现(`sim/pipe/ncopy.ys`)**

```asm
##################################################################
# ncopy.ys,把 src 中的 len 个字复制到 dst
# 返回 src 中正数(> 0)的个数
#
# 在这里填写你的姓名和学号
# 说明你如何修改了基准代码,以及为什么这样改
##################################################################
# 请保留本段
# 函数入口
# %rdi = src, %rsi = dst, %rdx = len
ncopy:

##################################################################
# 可以修改本段
    # 循环入口判断
    xorq %rax,%rax          # count = 0
    andq %rdx,%rdx          # len <= 0
    jle Done                # 若是,跳到 Done

Loop:
    mrmovq (%rdi), %r10     # 从 src 读取 val
    rmmovq %r10, (%rsi)     # 把 val 写入 dst
    andq %r10, %r10         # val <= 0
    jle Npos                # 若是,跳到 Npos
    irmovq $1, %r10
    addq %r10, %rax         # count++
Npos:
    irmovq $1, %r10
    subq %r10, %rdx         # len--
    irmovq $8, %r10
    addq %r10, %rdi         # src++
    addq %r10, %rsi         # dst++
    andq %rdx,%rdx          # len > 0
    jg Loop                 # 若是,回到 Loop
##################################################################
# 请保留以下代码
# 函数返回
Done:
    ret
##################################################################
# 在函数末尾保留这个标签
End:
```

### 编写规则

可以自由修改,须满足以下要求

- `ncopy.ys` 必须能处理任意长度的数组,评分会覆盖不同的长度,把 64 次复制直接写死会使函数只适用于特定输入
- `ncopy.ys` 必须能在 YIS 上正确运行,它应正确复制源数组,并在 `%rax` 中返回正数的个数
- `ncopy` 汇编后最多占 1000 字节,对包含 `ncopy` 的目标文件,可用下面的脚本检查函数长度

  ```bash
  ./check-len.pl < ncopy.yo
  ```

- `pipe-full.hcl` 必须通过 `../y86-code/` 和 `../ptest/` 中的回归测试,此处的 `ptest` 要求使用默认设置,`-i` 用于额外测试 `iaddq`

可以按需要为 PIPE 实现 `iaddq`,也可以在保持函数行为一致的前提下重排指令,用一条指令代替多条,删除或补充指令,关于循环展开,可以参考 CS:APP 第 3 版第 5.8 节

### 构建并运行

测试需要一个调用 `ncopy` 的驱动程序,`gen-driver.pl` 可以为指定的数组长度生成驱动程序,运行以下命令会生成两个预设驱动

```bash
make drivers
```

| 驱动文件 | 测试数组长度 | 正确复制后停机时的 `%rax` |
|---|---:|---:|
| `sdriver.yo` | 4 | 2 |
| `ldriver.yo` | 63 | 31(`0x1f`) |

每次修改 `ncopy.ys` 后,可以用 `make drivers` 重建驱动文件,每次修改 `pipe-full.hcl` 后,可以用以下命令重建模拟器

```bash
make psim VERSION=full
```

要同时重建模拟器和驱动程序,执行以下命令

```bash
make VERSION=full
```

用 GUI 分别测试 4 元素和 63 元素数组

```bash
./psim -g sdriver.yo
./psim -g ldriver.yo
```

两种长度都能在 PIPE 上正确运行后,继续做下面的测试

1. **用 YIS 运行驱动程序**,验证 `ncopy.ys` 在 ISA 模拟器上也能正确运行

   ```bash
   make drivers
   ../misc/yis sdriver.yo
   ```

2. **用 YIS 测试多种数组长度**,`correctness.pl` 会为从 0 到某个上限的各个长度生成驱动,默认上限为 65,还会测试几个更大的长度,脚本默认用 YIS 执行,逐项报告结果,每次运行生成的测试中,预期返回的正数个数会随机变化,因此比固定驱动的覆盖更广

   ```bash
   ./correctness.pl
   ```

   如果某个长度 `K` 出错,可以为该长度生成一个带检查代码,正数个数随机变化的驱动,再汇编并运行,把命令里的 `K` 换成实际长度

   ```bash
   ./gen-driver.pl -f ncopy.ys -n K -rc > driver.ys
   make driver.yo
   ../misc/yis driver.yo
   ```

   | 停机时的 `%rax` | 含义 |
   |---|---|
   | `0xaaaa` | 全部检查通过 |
   | `0xbbbb` | 返回的正数个数错误 |
   | `0xcccc` | `ncopy` 超过 1000 字节 |
   | `0xdddd` | 有源数据没有正确复制到目标位置 |
   | `0xeeee` | 紧邻目标区域前面或后面的某个字被改写 |

3. **用基准程序测试 PIPE**,两个预设驱动都能运行后,在 `../y86-code/` 运行基准测试,它会用 `psim` 运行程序,并将结果与 YIS 比较

   ```bash
   (cd ../y86-code; make testpsim)
   ```

4. **用回归测试检查 PIPE**,基准测试通过后,继续运行 `../ptest/` 中的回归测试,若你的 PIPE 实现了 `iaddq`,可用以下命令加入相关测试

   ```bash
   (cd ../ptest; make SIM=../pipe/psim TFLAGS=-i)
   ```

5. **用 PIPE 测试多种数组长度**,给 `correctness.pl` 加上 `-p`,用流水线模拟器执行刚才在 YIS 上做的同类测试

   ```bash
   ./correctness.pl -p
   ```

## 7. 评分

原文总览标注满分 190 分,其中 Part A 30 分,Part B 60 分,Part C 100 分

### Part A

共 30 分,三个 Y86-64 程序各 10 分,评分检查栈与寄存器的使用是否正确,以及各函数是否与 `examples.c` 中的示例 C 函数功能等价

- `sum.ys` 和 `rsum.ys` 的实现经检查无误,且 `sum_list` 和 `rsum_list` 各自在 `%rax` 中返回 `0xcba`,即可通过
- `copy.ys` 的实现经检查无误,且 `copy_block` 在 `%rax` 中返回 `0xcba`,把三个 64 位值正确复制到从 `dest` 开始的 24 字节中,同时保留其他内存位置的内容,即可通过

> **译注**,评分段把 `copy_block` 的返回值写成了`和`,并把后两个示例值写成了 `0x0b` 和 `0xc`,按第 4 节的测试数据及图 1 的函数定义,实际运算是 `0x00a ^ 0x0b0 ^ 0xc00 = 0xcba`

### Part B

按本节细则共 35 分

| 评分项 | 分值 |
|---|---:|
| 描述执行 `iaddq` 所需的计算步骤 | 10 |
| 通过 `y86-code/` 基准回归测试,验证模拟器仍能正确执行基准程序集 | 10 |
| 通过 `ptest/` 中针对 `iaddq` 的回归测试 | 15 |

### Part C

共 100 分,如果 `ncopy.ys` 或改造后的模拟器有任何一项前述必需测试失败,本部分记 0 分

- `ncopy.ys` 与 `pipe-full.hcl` 各 20 分,评估文件头中的修改说明和实现质量
- 性能表现占 60 分,计入性能分的前提是 `ncopy` 能在 YIS 上正确运行,且 `pipe-full.hcl` 通过 `y86-code/` 和 `ptest/` 的相关测试

性能以 **每元素时钟周期数(CPE)** 衡量,若复制 $N$ 个元素一共花费 $C$ 个周期,CPE 就是 $C/N$,PIPE 会显示整个程序的周期数,例如,在标准 PIPE 上用基准版 `ncopy` 复制 63 个元素,耗时 897 个周期,CPE 约为 $897/63 = 14.24$

调用 `ncopy` 和初始化循环会带来固定开销,因此,数组长度不同,CPE 也会不同,通常随着长度增加而下降,评分会分别测量长度 1 至 64 的 CPE,再对这 64 项取算术平均值

在 `sim/pipe/` 中运行下面的 Perl 脚本,可以模拟这些输入长度并得到平均 CPE

```bash
./benchmark.pl
```

原文给出的基准统计为 CPE 在 14.27 到 29.00 之间,平均为 15.18,要验证结果是否正确,可用 `correctness.pl`

原文给出的目标是平均 CPE 低于 9.00,作者的最佳实现为 7.48,设平均 CPE 为 $c$,性能分 $S$ 按下表计算

| 平均 CPE 的范围 | 性能分 $S$ |
|---|---:|
| $c > 10.50$ | 0 |
| $7.50 \le c \le 10.50$ | $20(10.50-c)$ |
| $c < 7.50$ | 60 |

`benchmark.pl` 和 `correctness.pl` 默认汇编并测试 `ncopy.ys`,用 `-f` 指定其他文件名,用 `-h` 查看完整参数列表

## 8. 提交说明

| 部分 | 提交文件 |
|---|---|
| A | `sum.ys`,`rsum.ys`,`copy.ys` |
| B | `seq-full.hcl` |
| C | `ncopy.ys`,`pipe-full.hcl` |

每个提交文件的文件头注释里应包含姓名和学号

提交时进入 `archlab-handout/`,将命令中的 `X` 改成 `a`,`b` 或 `c`,并将 `teamname` 改成你的学号,第二行给出了提交 Part A 的示例

```bash
make handin-partX TEAM=teamname
make handin-parta TEAM=teamname
```

提交后如果发现错误,可以加上 `VERSION=2` 提交修订版,此后每次重新提交都递增版本号

```bash
make handin-partX TEAM=teamname VERSION=2
```

可查看 `CLASSDIR/archlab/handin-partX` 来确认提交结果,原课程的权限允许列出目录和放入提交,对已有文件则限制读取和改写

## 9. 提示

- `sdriver.yo` 和 `ldriver.yo` 的规模都适合在 GUI 中调试,作者推荐用 GUI 单步观察程序
- 在 Unix 服务器上启动 GUI 前,应设置 `DISPLAY` 环境变量,下面是原文的 csh/tcsh 命令

  ```csh
  setenv DISPLAY myhost.edu:0
  ```

- 在某些 X 服务器上,以 GUI 模式启动 `psim` 或 `ssim` 时,**Program Code** 窗口最初会缩成一个图标,单击可展开
- 在某些运行于 Windows 的 X 服务器上,**Memory Contents** 窗口需要手动调整大小
- 如果把无效的 Y86-64 目标文件交给 `psim` 或 `ssim`,模拟器会因段错误退出
