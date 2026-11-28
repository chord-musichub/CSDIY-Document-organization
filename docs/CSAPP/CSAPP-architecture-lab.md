---
title: CSAPP-architecture lab思路
order: 5
---

**在此感谢本文主要笔者 25级开发组成员 Chord**

# Architecture-lab 学习思路

本文将讲解 architecture-lab 的做题方法,让我们更进一步了解汇编,流水线工作的神奇之处,各位可以先自己试着独立做一下,如果有什么地方卡壳了,再来看

ok,发车!

## 导入文本翻译

这个是 README 的翻译文本
```txt
这个目录包含完成 CS:APP Architecture Lab 所需的文件
  文件	              用途
Makefile	      提交实验解答
README	          当前这份文件清单
archlab.{ps,pdf}  实验说明,包含具体任务和要求
sim.tar	Y86-64    实验工具的 tar 压缩包
simguide.{ps,pdf} CS:APP 模拟器使用指南
```

这个是 archlab.pdf 的翻译文本
[点击下载](../assets/csapp-arch-archlab-zh.txt)

这个是 simguide.pdf 的翻译文本
[点击下载](../assets/csapp-arch-simguide-zh.txt)

> 下载后各位把后缀改成 .md 就可以正常观看了

以下是 Makefile 的文本翻译
```txt
# 默认队名和提交版本号
TEAM = bovik
VERSION = 1

# 提交时,将各部分的文件复制到对应目录
HANDINDIR-PARTA = /afs/cs/academic/class/15349-s02/archlab/handin-parta
HANDINDIR-PARTB = /afs/cs/academic/class/15349-s02/archlab/handin-partb
HANDINDIR-PARTC = /afs/cs/academic/class/15349-s02/archlab/handin-partc

sim:
	(cd sim; make)

# 用这个规则提交 Part A,运行 make handin-parta
handin-parta:
	cp sim/misc/sum.ys $(HANDINDIR-PARTA)/$(TEAM)-$(VERSION)-sum.ys
	cp sim/misc/rsum.ys $(HANDINDIR-PARTA)/$(TEAM)-$(VERSION)-rsum.ys
	cp sim/misc/copy.ys $(HANDINDIR-PARTA)/$(TEAM)-$(VERSION)-copy.ys

# 用这个规则提交 Part B,运行 make handin-partb
handin-partb:
	cp sim/seq/seq-full.hcl $(HANDINDIR-PARTB)/$(TEAM)-$(VERSION)-seq-full.hcl

# 用这个规则提交 Part C,运行 make handin-partc
handin-partc:
	cp sim/pipe/ncopy.ys $(HANDINDIR-PARTC)/$(TEAM)-$(VERSION)-ncopy.ys
	cp sim/pipe/pipe-full.hcl $(HANDINDIR-PARTC)/$(TEAM)-$(VERSION)-pipe-full.hcl

clean:
	rm -f *~ *.o
```

`handin-parta`,`handin-partb` 和 `handin-partc` 会把对应解答复制到原课程的 AFS 提交目录,并加上队名和版本号作为文件名前缀,例如默认情况下 `sum.ys` 会保存为 `bovik-1-sum.ys`

解包得到 `sim/` 后,顶层的 `sim` 目标会因为同名目录已存在而被 `make` 判为最新,要构建模拟器,可以进入 `sim/` 再运行 `make`,顶层的 `clean` 只清理当前目录中匹配 `*~` 或 `*.o` 的文件

> 建议各位粗略阅读译文后再继续接下来的学习,这样会更有条理

## 理解

这个 lab 分为 A B C 三个部分,难度层层递进,当然第一个难度也不小()

我们解压 sim.tar 后可以得到一个文件夹,之后我们的主要工作都是在 sim 内进行

根据 /sim 内的 README 我们可以知道文件树

|目录|用途|
|:---:|:---:|
|Makefile|构建整套 Y86-64 工具|
|README|当前这份说明|
|misc/|存放 yas、yis、hcl2c 和 hcl2v 的源码,以及 isa.c|
|seq/|存放 SEQ 和 SEQ+ 模拟器的源码,以及实验和课后题中用于修改 SEQ 的 HCL 文件|
|pipe/|存放 PIPE 模拟器的源码,以及实验和课后题中用于修改 PIPE 的 HCL 文件|
|y86-code/|存放书上的 .ys 示例程序,以及自动运行基准程序来测试新处理器设计的脚本|
|ptest/|存放测试处理器设计的自动回归测试脚本|

我们大致可以知道 `y86-code` 将会是我们之后的依照库,可以查找里面的示范代码来写汇编

而我们主要操作的文件是 `/misc`,里面也有与前几个 lab 类似的检测工具

按照要求我们需要先构建工具,在 sim/misc/ 下执行该指令
```bash
make clean
make
```

那么在了解大致的流程后我们便正式开始吧

## part A

按照要求我们先看 /misc/examples.c 里面要我们模拟什么过程

随后我们便可以发现该文件内有
```txt
ELE 数据格式
sum_list, rsum_list copy_block 函数
```

可见它是想要我们用汇编写链表求和(递归,非递归形式)以及复制数组的函数

但是具体怎么做呢,我们按照 /misc/README 文件可以知道  
我们主要使用的文件是 `yas` `yis `

|文件|用途|
|:---:|:---:|
|yas|将 Y86-64 汇编源码 .ys 转成目标文件 .yo|
|yis|执行 Y86-64 指令的模拟器|

所以我们大概明白了,我们需要写 .ys 文件,随后将其转换为 .yo 文件运行测试是否通过

### sum_list 函数

我们先在 /misc 创建一个文件 `sum_list.ys` 来实现第一个函数 `sum_list`

这里我们需要先学习下汇编是怎么写的,以 `/y86-code/asum.ys` 为例
```asm
# 从地址 0 开始 
	.pos 0
	irmovq stack, %rsp  # 设令栈的起始指针
	call main		    # 调用 main 函数
	halt			    # 程序暂停 

# 数组的四个元素
	.align 8
array:	.quad 0x000d000d000d  # 在当前位置插入数据
	.quad 0x00c000c000c0
	.quad 0x0b000b000b00
	.quad 0xa000a000a000

main:	irmovq array,%rdi
	irmovq $4,%rsi
	call sum  # sum(array, 4)
	ret

# long sum(long *start, long count)
# 从 %rdi 开始, 用 %rsi 计数
sum:	irmovq $8,%r8      # 立即数 8
	irmovq $1,%r9	       # 立即数 1
	xorq %rax,%rax	       # sum = 0
	andq %rsi,%rsi	       # 更新条件码
	jmp     test           # 跳到 test
loop:	mrmovq (%rdi),%r10 # 获得 *start
	addq %r10,%rax         # sum + 当前值
	addq %r8,%rdi          # start++
	subq %r9,%rsi          # count-- 更新条件码
test:	jne    loop        # Stop when 0
	ret                    # Return

# 栈从这里(地址)开始并且不断增长
	.pos 0x200
stack:
```

这就是一个大致的求和程序的结构,我们可以试着仿照这个格式来写

> 后续我们要用到的指令都是从 /y86-code 文件内的例子来找着用的,各位也可以试着独立写个简易的汇编程序跑一下

我们可以先理清求和函数需要做什么
大致的 C 语言程序是
```C
long sum_list(list_ptr ls)
{
    long val = 0;
    while (ls) {
	val += ls->val;
	ls = ls->next;
    }
    return val;
}
```

我们大致的操作是
```txt
1.引入参数 ls
2.设定变量 val = 0
3.写入循环,以 ls != 0 作为判定
4.val += ls->val
5.ls 指向下一个节点
6.ret
```

那么我们大致的写法是这样的
```asm
    .pos 0
    irmovq stack, %rsp
    call main
    halt

    .align 8		# 将当前地址对齐(8 字节倍数)
link_list:
    .quad 0x00a     # 第一个节点的 val
    .quad ele2      # 第一个节点的 next，存 node2 的地址
ele2:
    .quad 0x0b0     # 第二个节点的 val
    .quad ele3      # 第二个节点的 next，0 表示链表结束
ele3:
    .quad 0xc00     # 第三个节点的 val
    .quad 0x0       # 第三个节点的 next，0 表示链表结束

main:
    irmovq link_list, %rdi
    call sum_list
    ret

sum_list:
    xorq %rax, %rax # sum = 0
    andq %rsi, %rsi # Set CC
    jmp test
loop:
    mrmovq 0(%rdi), %r8  # val = 当前元素
    addq %r8, %rax       # sum += val
    mrmovq 8(%rdi), %rdi # ls = ls->next
test:
    andq   %rdi, %rdi    # 检查 ls 是否为空
    jne loop             # rdi != 0
    ret

    .pos 0x200
stack:

```

> 依照 archlab.md 的要求,链表的数据固定,为 node1(10)->node2(176)->node3(3072)->NULL

> `stack:` 标签与别的不同,你可能会好奇为什么 `.pos 0x200` 要写在 `stack:` 标签前面,是因为标签是表示汇编器在这一行的位置,这里我们要先跳到 0x200 的位置再让汇编器记录 `stack:` 标签,这样栈才有足够的空间

随后我们进行检测
```bash
./yas sum_list.ys
./yis sum_list.yo
```

返回结果
```txt
Stopped in 27 steps at PC = 0x13.  Status 'HLT', CC Z=1 S=0 O=0
Changes to registers:
%rax:	0x0	0xcba
%rsp:	0x0	0x200
%r8:	0x0	0xc00
```

可以看到 %rax 求和值为 0xcba 符合我们的预期,故该函数完成,恭喜你

### rsum_list 函数

同样我们先设想 rsum_list 的 C 语言程序
```C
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
```

大致流程跟上一个函数差不多,所以我们直接给出汇编
```asm
    .pos 0
    irmovq stack, %rsp
    call main
    halt

    .align 8
link_list:
    .quad 0x00a     # 第一个节点的 val
    .quad ele2      # 第一个节点的 next，存 node2 的地址

ele2:
    .quad 0x0b0     # 第二个节点的 val
    .quad ele3      # 第二个节点的 next，0 表示链表结束
ele3:
    .quad 0xc00     # 第三个节点的 val
    .quad 0x0       # 第三个节点的 next，0 表示链表结束

main:
    irmovq link_list, %rdi
    call rsum_list
    ret

rsum_list:
    andq %rdi, %rdi      # 判断 ls 是否为空
    je empty

    mrmovq 0(%rdi), %r8  # val = 当前元素
    pushq %r8            # 把 val 的值推入栈内保存
    mrmovq 8(%rdi), %rdi # ls = ls->next
    
    call rsum_list       # 递归调用
    popq %r8             # 将存入的 val 取出
    addq %r8, %rax       # 将当前元素的值加到返回值上
    ret
empty:
    xorq %rax, %rax
    ret

    .pos 0x200
stack:

```

返回结果同上个函数,相比起上个函数我们这里用存数据的方法来实现了递归式的调用

紧接着我们来写下一个函数吧!

### copy_block 函数

同样先把C的代码写出来
```C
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

这里我们需要接收三个参数 1.起始数组(地址) 2.目标数组(地址) 3.数组长度  
然后实现数组的复制, result 是数组内各个数组异或的结果

这里教材给我们规定了两数组的位置以及数值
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

按照计算结果,我们预期异或结果是  
result = 0xcba

了解了基本原理我们就来写汇编吧!

大致的汇编如下
```asm
    .pos 0
    irmovq stack, %rsp
    call main
    halt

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

main:
    irmovq src, %rdi  # 第一个参数,源数组的地址
    irmovq dest, %rsi # 第二个参数,目标数组的地址
    irmovq $3, %rdx   # 第三个参数,数组的长度
    call copy_block
    ret

copy_block:
    xorq %rax, %rax     # 初始化 result = 0
    irmovq $1, %r10     # 设定常量 1
    irmovq $8, %r9      # 设定常量 8
    jmp test
loop:
    mrmovq 0(%rdi), %r8 # val = *src
    addq %r9, %rdi      # src++

    rmmovq %r8, 0(%rsi) # *dest = val
    addq %r9, %rsi      # dest++

    xorq %r8, %rax      # result ^= val

    subq %r10, %rdx     # len--
test:
    andq %rdx, %rdx     # 判断 len 是否大于 0
    jg loop
    ret

    .pos 0x200
stack:
    
```

最后我们运行结果如果
```txt
Stopped in 39 steps at PC = 0x13.  Status 'HLT', CC Z=1 S=0 O=0
Changes to registers:
%rax:	0x0000000000000000	0x0000000000000cba
%rsp:	0x0000000000000000	0x0000000000000200
%rsi:	0x0000000000000000	0x0000000000000048
%rdi:	0x0000000000000000	0x0000000000000030
%r8:	0x0000000000000000	0x0000000000000c00
%r9:	0x0000000000000000	0x0000000000000008
%r10:	0x0000000000000000	0x0000000000000001

Changes to memory:
0x0030:	0x0000000000000111	0x000000000000000a
0x0038:	0x0000000000000222	0x00000000000000b0
0x0040:	0x0000000000000333	0x0000000000000c00
0x01f0:	0x0000000000000000	0x000000000000006f
0x01f8:	0x0000000000000000	0x0000000000000013
```

可以看到 %rax = 0xcba 符合我们的预期,恭喜

> 这里小提示: 默认传入参数的寄存器顺序为 1.%rdi 2.%rsi 3.%rdx
 4.%rcx 5.%r8 ......贴主这里一直记不住()

## part B

好,一鼓作气,现在我们来看看 partB 的内容,根据教材,这里 partB 要求我们在 `sim/seq/` 下扩展顺序处理器 SEQ,使他支持 `iaddq` 指令,为此我们需要修改 `seq-full.hcl`
> 该文件实现了教材中的 SEQ 控制逻辑,也声明了实现时会用到的常量

### iaddq 指令解析

`iaddq`拆开看就是 i(immediate)-add-q(64位)

可知我们要实现的指令效果就是对一个数进行,立即数的加法

比如:
```txt
iaadq $3, %rdi -> %rdi = %rdi + 3
```

### 拓展顺序指令处理器

打开 `sim/seq/seq-full.hcl` 我们便可以看到出题人留下的信息
```txt
Your task is to implement the iaddq instruction
The file contains a declaration of the icodes
for iaddq (IIADDQ)
Your job is to add the rest of the logic to make it work
```

可知我们要做的是完善目前这个文件让 `iaddq` 指令能正常使用

> 建议各位先看看文件原文注释内容~~~英文内容虽多~~~,这样会更方便理解处理器的运作规律

其中我们知道 `iaddq` 的编号是 `IIADDQ`,但是目前缺少让他实际执行的控制逻辑

所以我们先不妨想想 `iaddq` 具体做了哪些事情

具体来讲 `iaddq` 做了这几个步骤(以 iaadq $3, %rdi 为例)
|阶段|(处理器)行为|
|:---:|:---:|
|取指|辨认`iaddq`,取立即数 3 和 %rdi 的编号|
|译码|用 %rdi 读出寄存器的旧值|
|执行|算出相加结果,并且更新条件码|
|访问|读取指定内存上的值(这里用不到,跳过该步骤)|
|写回|把计算结果写回 %rdi|
|更新PC|指向下一条指令|

现在明确了步骤我们就一个一个来写吧!

### 取指

我们直接看代码中的 `Fetch Stage` 部分

其中
```txt
bool instr_valid = icode in 
	{ INOP, IHALT, IRRMOVQ, IIRMOVQ, IRMMOVQ, IMRMOVQ,
	       IOPQ, IJXX, ICALL, IRET, IPUSHQ, IPOPQ };
```
是判断该指令是否合法的,显然我们要在末尾加上我们的 `iaddq` 即 `IIADDQ`

```txt
bool instr_valid = icode in 
	{ INOP, IHALT, IRRMOVQ, IIRMOVQ, IRMMOVQ, IMRMOVQ,
	       IOPQ, IJXX, ICALL, IRET, IPUSHQ, IPOPQ, IIADDQ};
```

同样下面这两个也需要加上该指令
```txt
bool need_regids =
	icode in { IRRMOVQ, IOPQ, IPUSHQ, IPOPQ, 
		     IIRMOVQ, IRMMOVQ, IMRMOVQ, IIADDQ };

bool need_valC =
	icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IJXX, ICALL, IIADDQ};
```
分别表示是否需要寄存器和立即数

如果各位看不太懂 .hcl 的语法,这里可以稍微讲一下
<details>

<summary>点我打开</summary>

我们看一个 .hcl 的文件时

例如:
```txt
word f_stat = [
	imem_error: SADR;
	!instr_valid : SINS;
	f_icode == IHALT : SHLT;
	1 : SAOK;
];
```

可以理解为是 C 的条件赋值

具体来说格式是
```txt
条件 : 赋的值
```

所以这里 
```C
f_stat = imem_error ? SADR : (!instr_valid ? SINS : (f_icode == IHALT ? SHLT : SAOK));
```
> 所以 1 可以理解为是 if 判断句的 else 是用来兜底的选择

很好迁移,对吧?

另一种语法则是
```asm
bool need_valC =
	f_icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IJXX, ICALL };
```

是一种布尔赋值,语法有点像 python,如果 f_icode 等于花括号内的任意值则 need_valC 为 1,否则为 0

</details>

### 译码

进入 `Decode Stage` 区我们会看到他有两个取的位置,一个是 A source,一个是 B source,A/B 分别代表什么?

这里我们要到 `sim/seq/sim.h` 去找答案,文件内写着
```C
/* Get ra out of one byte regid field */
#define GET_RA(r) HI4(r)

/* Get rb out of one byte regid field */
#define GET_RB(r) LO4(r)
```

可知 rA 是我们取值的高四位, rB 是我们取指的低四位

这里我们要读的是寄存器的编号,而 yas 编译时已经默认 iaddq 的寄存器的编码形式是 FX(F 表示空着, X 表示我们指定的寄存器编号),自然是要读取低四位的值,所以在 SrcB 加上我们的指令
```txt
word srcB = [
	icode in { IOPQ, IRMMOVQ, IMRMOVQ, IIADDQ } : rB;
	icode in { IPUSHQ, IPOPQ, ICALL, IRET } : RRSP;
	1 : RNONE;  # Don't need register
];
```

同样最终我们也是要写回到 rB 的所以在下面的终点处也加上我们的指令
```txt
## What register should be used as the E destination?
word dstE = [
	icode in { IRRMOVQ } && Cnd : rB;
	icode in { IIRMOVQ, IOPQ, IIADDQ } : rB;
	icode in { IPUSHQ, IPOPQ, ICALL, IRET } : RRSP;
	1 : RNONE;  # Don't write any register
];
```
> 这里写在第二行而不是第一行,是因为第一行要求指令只有其条件(Cnd)成立才会写入,比如 > = <,我们这里的加法运算无论哪种条件都要写入所以放在第二行

如果各位对这一部分还是不太明白可以点击下面按键,了解处理器如何处理指令的
<details>

<summary>点击展开</summary>

还记得我们在 attack-lab 的内容吧  
比如下面这个机器码
```txt
c0 f7 08 00 00 00 00 00 00 00
```

c0 是我们指令的编号, f7 则是我们寄存器的编号(f 表示为空), 08 则是我们的立即数(按照小端序排放)

c0 里面(高四位是 icode,第四位是 ifun)

其中 icode 区分指令类别,比如这里 c 就对应我们的 iaddq, ifun 表示功能编号(例如有的指令 0 表示加法功能, 1 表示减法功能),这里我们的 0 表示 iaddq 的加法(也仅有加法功能)

寄存器编号的识别方式取决于我们编译时候对指令的定义,有的指令是 f7 取值,有的指令是 7f 取值,也就是说,我们取高四位还是低四位是根据我们的定义来的

关于 f7 或是 7f 取值其实是图方便,利于用同一套计算公式,比如
```txt
rmmovq %r8, 8(%rdi) rA->%r8 rB->8(%rdi)
mrmovq 8(%rdi), %r8 rA->%r8 rB->8(%rdi)
```
只是换了个读取方向,就能用同一套计算方式,自然方便

例子中寄存器编号部分有个 f 是因为 iaddq 指令只需要一个寄存器,如果是需要两个寄存器的指令则这个 f 会是另一个寄存器的编号

比如机器码 60 87 表示 addq %r8, %rdi(60->addq 8->%r8 7-> %rdi)

这里我们 iaddq 在 yas 里面是按照低四位取值,所以我们上面才会让 rB 来承接

而立即数部分按照小端序排放是因为这样可以有效缩短读取长度  
比如数 0x0000001234 小端序就是 34 12 00 00 00 00 处理器读取时可以从起始地址直接读到低位的值,减少读取长度

</details>

### 执行

接下来便是 `Execute Stage` 部分,我们需要把立即数和寄存器旧值丢到
 ALU 去做计算,这里加法我们需要两个数据一个是寄存器旧值,一个是立即数

在该文件的开头我们可以看到这几个注释
```txt
wordsig valC	  'valc'		# Constant from instruction
wordsig valA	'vala'			# Value from register A port
wordsig valB	'valb'			# Value from register B port
wordsig valE	'vale'			# Value computed by ALU
```

可以知道 valC 就是代指我们要的立即数, valB 就是我们要在 B口 拿到的寄存器旧值, valE 则是我们投入 ALU 之后的计算结果

因此我们在这几个地方把我们的指令写进去
```txt
word aluA = [
	icode in { IRRMOVQ, IOPQ } : valA;
	icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IIADDQ } : valC;
	icode in { ICALL, IPUSHQ } : -8;
	icode in { IRET, IPOPQ } : 8;
	# Other instructions don't need ALU
];

word aluB = [
	icode in { IRMMOVQ, IMRMOVQ, IOPQ, ICALL, 
		      IPUSHQ, IRET, IPOPQ, IIADDQ } : valB;
	icode in { IRRMOVQ, IIRMOVQ } : 0;
	# Other instructions don't need ALU
];
```

同时别忘了更新状态码(CC)
```txt
bool set_cc = icode in { IOPQ, IIADDQ };
```
> 这里更新状态码是为了记录计算结果状态,比如:正负,溢出,是否为零

### 访问

如上文所说我们这里不涉及内存操作可以直接跳过

### 写回

同理这里 ALU 计算完后会自动返回给原寄存器(因不涉及内存操作)所以我们也可以跳过

### 更新PC

我们当前的指令执行完后会正常往下继续执行下一指令,也就是在当前分支之后的地址  
根据文件开头的注释
```txt
wordsig valP	  'valp'		# Address of following instruction
```
我们知道 new_PC 中
```txt
word new_pc = [
	# Call.  Use instruction constant
	icode == ICALL : valC;
	# Taken branch.  Use instruction constant
	icode == IJXX && Cnd : valC;
	# Completion of RET instruction.  Use value from stack
	icode == IRET : valM;
	# Default: Use incremented PC
	1 : valP;
];
```

valP 是默认成立的分支,也就是说我们的指令默认在结束后会执行该分支的下一条,所以这里我们不需要修改任何东西

### 验证

写完后我们赶紧来测试下

先编译(纯终端版本)
```bash
# 在根目录 /sim 运行
make -C misc hcl2c LCFLAGS='-O1 -fcommon'
make -C seq VERSION=full GUIMODE= TKINC= TKLIBS= CFLAGS='-Wall -O2 -std=gnu17 -fcommon'
```

如果想进行图形化 GUI 调试,可以输入以下内容来编译
```bash
# 先安装依赖
sudo apt install tcl8.6-dev tk8.6-dev
# 在根目录 /sim 运行
make -C seq VERSION=full \
  GUIMODE='-DHAS_GUI -DUSE_INTERP_RESULT' \
  TKINC='-I/usr/include/tcl8.6' \
  TKLIBS='-ltk8.6 -ltcl8.6' \
  CFLAGS='-Wall -O2 -std=gnu17 -fcommon -fdata-sections -Wl,--gc-sections'
```

进入图形化调试
```bash
# /seq 下运行
./ssim -g ../y86-code/asumi.yo
```
> 这里的测试程序是 asumi.yo 各位想用别的测试程序来测试 iaddq 也可以在图形化界面更改路径

> 通过图形化调试你能更直观感受各个指令间怎么工作的,各位可以多探索探索

调试若是没问题,随后进行终端测试
```bash
# /seq 下运行
./ssim -t ../y86-code/asumi.yo
```

基准测试
```bash
# /seq 下运行
cd ../y86-code; make testssim

cd ../ptest; make SIM=../seq/ssim
cd ../ptest; make SIM=../seq/ssim TFLAGS=-i
```

正常情况下你会看到一堆 Succeed

至此恭喜你完成了 part B

## part C

接下来是这个 lab 最核心的部分,根据教材我们需要优化 `ncopy` 和 `PIPE` 两个内容

首先 part C 要求我们实现 ncopy 函数它能对任意长度的数组进行复制,同时返回数组中 >0 的有效数据的个数(%rax)

同时我们需要优化 pipe-full 来使 ncopy 尽可能快的执行

所以优化是我们本次的目的

为了更加全面的了解他的运作原理,我们需要先理解 ncopy 函数在 ncopy.ys 的实现,从而更好操刀

```asm
#/* $begin ncopy-ys */
##################################################################
# ncopy.ys - Copy a src block of len words to dst.
# Return the number of positive words (>0) contained in src.
#
# Include your name and ID here.
#
# Describe how and why you modified the baseline code.
#
##################################################################
# Do not modify this portion
# Function prologue.
# %rdi = src, %rsi = dst, %rdx = len
ncopy:

##################################################################
# You can modify this portion
	# Loop header
	xorq %rax,%rax		# count = 0;
	andq %rdx,%rdx		# len <= 0?
	jle Done		    # if so, goto Done:

Loop:	
    mrmovq (%rdi), %r10	# read val from src...
	rmmovq %r10, (%rsi)	# ...and store it to dst
	andq %r10, %r10		# val <= 0?
	jle Npos		    # if so, goto Npos:
	irmovq $1, %r10
	addq %r10, %rax		# count++
Npos:	
    irmovq $1, %r10
	subq %r10, %rdx		# len--
	irmovq $8, %r10
	addq %r10, %rdi		# src++
	addq %r10, %rsi		# dst++
	andq %rdx,%rdx		# len > 0?
	jg Loop			    # if so, goto Loop:
##################################################################
# Do not modify the following section of code
# Function epilogue.
Done:
	ret
##################################################################
# Keep the following label at the end of your function
End:
#/* $end ncopy-ys */

```

通过对文件的分析,我们可以明白要想让这个数组的复制过程更加地迅速,我们需要减少不必要的复制跳转,以及别的优化方式

这里我们分开优化先从比较好下手的 ncopy.ys 开始

### ncopy.ys 优化

#### 临时变量提为常量

先说第一个比较好的优化点

我们可以发现函数内大量使用了立即数 `1` `8`,我们完全可以用寄存器存下这些值然后反复使用从而提高效率

先写好两个常量
```asm
irmovq $1, %r8	# 常量 1     
irmovq $8, %r9  # 常量 8
```
然后把中间的立即数部分替换为我们的常量即可

#### 减少不必要的条件码变化指令

`Npos` 处 subq 指令本身就能够变化状态码,不需要我们在后面再执行 andq %rdx,%rdx 进行判断,所以我们可以把这行删掉,把 subq 指令放在 Npos 末尾处即可

#### 流水线优化

我们可以知道该程序是一个时钟周期一次运行的

在该 part 的目录下 `psim.c` 文件可以看到该内容
```C
/* Run pipeline for one cycle */
/* Return status of processor */
/* Max_instr indicates maximum number of instructions that
   want to complete during this simulation run.  */
static byte_t sim_step_pipe(word_t max_instr, word_t ccount) {}
```

说明该程序是按照同一个流水线进行的,流水线的各个阶段由同一个时钟驱动

这意味着什么?

这意味着我们的指令会在同一个流水线运行,一个流水线可以在同一拍下执行多个指令(但是注意他们不能同时处于同一个阶段,比如 A 指令在译码阶段, B 指令就不能处于译码阶段它可以是执行,访问或者写回状态)

大致图像感受就是
```txt
# 同一个流水线
1.
阶段1 阶段2 阶段3 阶段4
  A  -> B  -> C  -> D  
2.
阶段1 阶段2 阶段3 阶段4
  E  -> A  -> B  -> C  -> D(完成指令)
```

这对于我们的优化有什么用呢?

回到我们的 ncopy.ys 程序,我们不妨发现这一段
```asm
Loop:	
	mrmovq (%rdi), %r10	# read val from src...
	rmmovq %r10, (%rsi)	# ...and store it to dst
	andq %r10, %r10		# val <= 0?
	jle Npos		    # if so, goto Npos:
	addq %r8, %rax		# count++
Npos:
	addq %r9, %rdi		# src++
	addq %r9, %rsi		# dst++
	subq %r8, %rdx		# len--
	jg Loop			    # if so, goto Loop:

```

`mrmovq` 要到访存阶段(M)才能把元素读出来,但紧跟着的 `rmmovq` 在译码阶段(D)就需要 %r10 里的值

此时 `mrmovq` 还在执行阶段(E)算地址,所以 处理器会让 `rmmovq` 等一拍,显然在这其中浪费了很多时间

在这两个指令后有一条指令 addq %r9, %rdi 他并不涉及 %r10 的操作,并且在逻辑上改变顺序不会影响程序的结果(不受 jle 影响),若是我们把它放到两个 movq 指令中间,就可以让处理器在等 mrmovq 完成期间去处理别的指令,从而提升我们的效率

> 这里是典型的 load/use 冒险,相邻的指令要用还未处理好的数据导致等拍

顺着流水线的知识我们可以稍微讲一下 CPU 内部的取指控制逻辑,感兴趣可以点开
<details>

<summary>点我打开</summary>

没错 cpu 是会预判的,你信不?

我们不妨举个例子

像是 cpu 遇到这些指令
```asm
	jle Npos		    # if so, goto Npos:
	addq %r8, %rax		# count++
Npos:
	addq %r9, %rsi		# dst++
	subq %r8, %rdx		# len--
	jg Loop	
```

我们不妨假设 cpu 会默认 jle 条件成立,于是在对 jle Npos 指令完成取指后就会对 Npos 的下一条指令进行取指

| 时钟 | 执行 | 译码 | 取指 |
|:---:|:---:|:---:|:---:|
| 第 1 拍 | … | … | `jle Npos`,预测会跳 |
| 第 2 拍 | … | `jle Npos` | 取 `Npos` 的第 1 条 |
| 第 3 拍 | `jle Npos`,算出实际跳转结果 | `Npos` 的第 1 条 | 取 `Npos` 的第 2 条 |

若是这时第 3 拍发现 jle Npos 计算结果并不成立,这意味着 cpu 猜错了于是会在下一拍从 addq %r8, %rax 开始取指,这便浪费了几个周期的时间

但若是 cpu 预测对了,接下来的指令可以直接执行,大大节省了时间

当然现代的预测逻辑会更加复杂,这里只是示意讲解,但各位也可从中发现了这种 "贪心" 的趣味,同时在一定程度上也可以提升我们的运行效率

</details>

#### 循环展开

各位不妨想想

我们现在是一个循环读取一个数据,随后两个指针往后移一位

若是现在我们一个循环读两个数据,随后两个指针往后移两位

是不是能减少多余的指针移动操作?

所以这里我们思路是修改循环的逻辑,让它一次读两个数据,对于奇数长的数组我们再单独处理

大致汇编是这样
```asm
# You can modify this portion
	# Loop header
	xorq %rax,%rax  # count = 0;
	andq %rdx,%rdx	# len <= 0?
	jle Done		# if so, goto Done:

	irmovq $1, %rcx	# 常量 1     
	irmovq $16, %r8 # 常量 16
	irmovq $2, %r9  # 常量 2

	subq %r9, %rdx  # len < 2?
	jl Single		# if so, goto Single:

Loop:
	mrmovq (%rdi), %r10	   	# read val1 from src...
	mrmovq 8(%rdi), %r11   	# read val2 from src...,同时填充上条指令取指的空档
	rmmovq %r10, (%rsi)    	# ...and store val1 to dst,同时填充上条指令取指的空档
	rmmovq %r11, 8(%rsi)   	# ...and store val2 to dst
	
	andq %r10, %r10		# val1 <= 0?
	jle NposVal1		# if so, goto NposVal1:

	addq %rcx, %rax		# count++
NposVal1:
	andq %r11, %r11		# val2 <= 0?
	jle NposVal2		# if so, goto NposVal2:

	addq %rcx, %rax		# count++
NposVal2:
	addq %r8, %rdi		# src += 2
	addq %r8, %rsi		# dst += 2
	subq %r9, %rdx		# len >= 2?
	jge Loop			# if so, goto Loop:
Single:
	addq %r9, %rdx		# len += 2,恢复真正的长度值
	je Done		    	# if len == 0, goto Done:

	mrmovq (%rdi), %r10	# read val from src...
	rmmovq %r10, (%rsi)	# ...and store it to dst
	andq %r10, %r10		# val <= 0?
	jle Done		    # if so, goto Done:
	addq %rcx, %rax		# count++

```

里面包含了我们之前的优化方案

那么 ncopy.ys 就先优化到这里,接下来我们来优化处理器

### pipe-full.hcl 优化

#### 取指预测策略优化

正如上文所说我们可以试着,对取指的策略进行优化,让 cpu "猜的"更准,从而提升我们的效率

那么如何优化策略呢?

我们先看看目前的策略是怎么工作的

我们可以先看看最后的 PC 路由是怎么确定的
```asm
## What address should instruction be fetched at
word f_pc = [
	# Mispredicted branch.  Fetch at incremented PC
	M_icode == IJXX && !M_Cnd : M_valA;
	# Completion of RET instruction
	W_icode == IRET : W_valM;
	# Default: Use predicted value of PC
	1 : F_predPC;
];
```
> 对应词条含义可以到 /misc/isa.c 文件去看具体实现

这里稍微讲讲流水线寄存器的相关工作原理
<details>

<summary>点我展开</summary>

对于流水线寄存器他们存有自己的信息
|阶段|信息|
|:---:|:---:|
|F|保存取指要用的预测PC|
|D|保存等待译码的信息|
|E|保存等待执行的信息|
|M|保存等待访存的信息|
|W|保存等待写回的信息|

那么在不同阶段,寄存器之间有自己的关联

F阶段 cpu 通过翻译机器码,获取如下信息
```txt
icode = 指令类别编号
ifun = 同一类别的功能编号
rA = 高四位的寄存器编号
rB = 低四位的寄存器编号
valC = 8 字节常量
valP = 按照顺序,下一条指令的地址(并非跳转的目标地址)
```

D阶段 cpu 通过取指的寄存器,进一步分析,获得如下信息
```txt
srcA = A 路要读的寄存器编号
valA = 给 A 路准备的值
srcB = B 路要读的寄存器编号
valB = 给 B 路准备的值
dstE = valE 要写入的寄存器编号
dstM = valM 要写入的寄存器编号
```

E阶段 cpu 进一步处理
```txt
valE = ALU 算出的结果
Cnd = 用 ifun 指定的条件检查条件码后,得到的真假结果
```

M阶段 cpu 进一步处理
```txt
valM = 从内存读出的值
```

W阶段 cpu 做最后确认
```txt
如果 dstE dstM 有效则将数值写入寄存器
```

我们用个实际例子来看,比如 mrmovq 8(%rdi), %r10
```txt
F: 指令地址 0x200
机器码: 50 a7 08 00 00 00 00 00 00 00
可以确认
	f_icode = 5 = mrmovq
	f_ifun = 0
	rA = 0xA = %r10
	rB = 0x7 = %rdi
	f_valC = 8
	f_valP = 0x200 + 0xA = 0x20A

拍末,这些信息存进 D 流水线寄存器,下一拍,译码就能用 D_rA,D_rB,D_valC 这些名字读取它们

D:
	d_srcA = RNONE -> 这条指令不用 A 路读取寄存器旧值
	d_srcB = %rdi 的编码 -> 从 D_rB 得到
	d_valB = %rdi 的值
	d_dstE = RNONE -> ALU 算出的地址只供访存用
	d_dstM = %r10 的编码

拍末, E 流水线寄存器接过这些信息

E:
	e_valE = E_valB + E_valC = 0x108

拍末, M 流水线寄存器接过这些信息

M:
	m_valM = *(M_valE)

拍末, W 流水线寄存器接过这些信息

W:
	*(W_dstM) = W_valM
```

</details>

可以看到 pc 的路由有三个分支
```txt
1.当该指令为跳转指令但依据计算结果不应跳转(即预测失败的情况),PC:M_valA
2.当该指令为 ret 时,PC:W_valM
3.当上述都不是的时候(即预测成功的情况),PC:F_predPC
```

我们可以大致知道 cpu 是怎么选择 pc 的了

这里我们想要优化的是预测逻辑所以主要针对的是 jmp 类型指令,也就是跳转指令

而 jmp 指令后跟的一般是要跳转的地址

也就是说在取指阶段我们会拿到这些值
```txt
jle Done
指令地址 0x100 | Done 地址 0x200
F:
	f_icode = 7 = IJXX
	f_ifun = 1 -> C_LE -> jle
	f_valC = 0x200
	f_valP = 0x100 + 0x9 = 0x109

这里不需要源寄存器
```

但是否跳转还是取决于我们的 E 阶段计算
```txt
E:
	E_icode = IJXX
	E_ifun = C_LE
	E_valA = D_valA = f_valP = 0x109
	E_valC = 0x200
	e_Cnd = (根据上条指令修改的条件码以及 C_LE 进行判断,这里我们假设为 0) = 0
```

对应上面的条件, e_Cnd = 0 同时也属于 IJXX 指令类型,自然就进入了我们的第一个分支所以接下来 pc = M_valA = 0x109 也就是顺序下的下一条指令

同时我们还需要知道这个 F_predPC 是怎么工作的

```asm
# Predict next value of PC
word f_predPC = [
	f_icode in { IJXX, ICALL } : f_valC;
	1 : f_valP;
];
```

这样我们就知道大致的选址逻辑了
```txt
对指令进行判断
{
	1.为 jmp 类指令 && 计算结果不跳 -> 按照顺序进行下一条指令(M_valA)
	2.为 ret 指令 -> 正常进行(W_valM)
	3.为 预测跳转的值
	{
		1.为 jmp 类指令 -> 该指令指向的跳转值(f_valC)
		2.兜底 -> 按照顺序进行下一条指令(f_valP)
	}
}
```

我们可以看到目前的预测策略比较简单,如果是跳转指令就默认为跳转,但这样其实容错率很低

我们若是想让 cpu 预测更准就需要修改 f_predPC 的内容

依照我们现有的汇编看看什么情况下我们才跳

目前跳转的情况有五种
```txt
jle Done     # 向下跳 #通常情况:不跳转
jl Single    # 向下跳 #通常情况:不跳转
jle NposVal1 # 向下跳 #通常情况:不跳转/跳转
jle NposVal2 # 向下跳 #通常情况:不跳转/跳转
jge Loop     # 向上跳 #通常情况:跳转
```

可以看到如果按照我们的旧预测逻辑(默认跳转),有将近 4/5 的指令是预测错误的,同时这些指令有个共同点,都是向下跳

所以如何让预测更准?

我们不妨这样想
```txt
按照 跳转地址 与 指令地址 的相对位置进行计算
1.若是 跳转地址 在 指令地址 的下侧,我们预测不跳转
2.若是 跳转地址 在 指令地址 的上侧,我们预测跳转
```

这样在一定程度上可以增加预测的准确度

我们可以对该词条这么修改
```asm
# Predict next value of PC
word f_predPC = [
	f_icode == ICALL : f_valC;
	f_icode == IJXX && f_valC < f_valP : f_valC;
	1 : f_valP;
];
```

这样就实现了我们想要的效果

但是这只是修改了取指的阶段,我们知道最后实际执行还与 E 阶段的计算结果有关,所以我们还需要修改 E 部分的内容

这里我们引入 `bubble` 和 `stall` 的概念
<details>

<summary>点击打开</summary>

bubble 就是流水线里的一个空操作,试想,如果 cpu 发现预测的指令错了,那么提前载入的指令就应该要废除,然后接收新的正确指令

但若是按照流水线的工作原理下个时钟周期,错误指令就要推到 E 阶段执行了,我们怎样才能拦截?

bubble 就是做这个的

我们有 5 种 bubble 分别对应 5 个阶段
```txt
F_bubble
D_bubble
E_bubble
M_bubble
W_bubble
```

> 其中当某个 bubble 值为 1 时,会在该阶段的下一拍塞入一个空操作,从而实现拦截现有指令的效果

也就是说若 E_bubble = 1 会拦截 D 里的指令,使这一拍进不了 E

其中 F/W_bubble 固定为 0

那若是某些指令你仍需要只是想暂停一会呢?

这里就有另外一个操作 `stall`

同 bubble 一样 stall 也有 5 种
```txt
F_stall
D_stall
E_stall
M_stall
W_stall
```

当 stall = 1 时会让当前状态的指令暂停(即本阶段数据还是会计算,但是不更新结果,从而避免传给下一阶段使用)

通常 stall 是一连串的,例如 E 阶段暂停,那么 F D 阶段都会暂停,这样才能避免指令之间的顺序正常

</details>

那么这意味着什么?

我们修改了取指的逻辑,这可能会影响我们后面 stall 和 bubble 的判断结果(即在 E 阶段判断条件成立/不成立之后,我们要怎么做)

为了结果符合我们的预期,我们还需要看看 stall 和 bubble 的逻辑

我们知道在 E 阶段有两种情况
```txt
1.预测成功
2.预测失败
```

按照我们的逻辑 cpu 要怎么正常处理呢?

| 预测结果 | 流水线怎么处理 |
|:---:|:---:|
| 预测成功 | 不会插入气泡 |
| 预测失败 | `D_bubble` 和 `E_bubble` 都置 `1`,前者挡住 **F → D**,后者挡住 **D → E**,把两条错路指令丢掉 |

我们需要让他们对应的 "反应" 正常进行,所以我们需要着重看 E D 阶段的 bubble
> 这里用不到暂停的逻辑,所以 stall 不关注

我们可以在源文件找到
```asm
bool D_bubble =
	# Mispredicted branch
	(E_icode == IJXX && !e_Cnd) ||
	# Stalling at fetch while ret passes through pipeline
	# but not condition for a load/use hazard
	!(E_icode in { IMRMOVQ, IPOPQ } && E_dstM in { d_srcA, d_srcB }) &&
	  IRET in { D_icode, E_icode, M_icode };

bool E_bubble =
	# Mispredicted branch
	(E_icode == IJXX && !e_Cnd) ||
	# Conditions for a load/use hazard
	E_icode in { IMRMOVQ, IPOPQ } &&
	 E_dstM in { d_srcA, d_srcB};
```

我们先来看第一个判断条件 `# Mispredicted branch` 预判错误的分支

按照现有的逻辑,我们可以有这个真值表(0不跳/1跳)
|预测情况|真实情况|预判正确性|bubble|
|:---:|:---:|:---:|:---:|
|0|0|正确|1|
|0|1|错误|0|
|1|0|错误|1|
|1|1|正确|0|

我们会发现有的情况预测正确但是缺插入了 bubble,有的预测失败却没有插入 bubble,这并不是我们所想要的

通过真值表我们可以发现,当预测情况为 0 时结果与我们相反,当预测情况为 1 时结果与我们相符,所以我们要做的是修正在预测情况为 0 时的逻辑问题

我们已知真实情况由 e_Cnd 表示,预测情况是怎么表示的呢?

其实就是我们之前 valA valC 之间的大小比较,即 预测结果 = E_valC < E_valA

这样我们就可以表示 预测结果 和 真实结果 了,随即我们对两个 bubble 进行修改
```asm
bool D_bubble =
	# Mispredicted branch
	(E_icode == IJXX && (
	(E_valC < E_valA && !e_Cnd) || 
	(E_valC > E_valA && e_Cnd))) ||
	# Stalling at fetch while ret passes through pipeline
	# but not condition for a load/use hazard
	!(E_icode in { IMRMOVQ, IPOPQ } && E_dstM in { d_srcA, d_srcB }) &&
	  IRET in { D_icode, E_icode, M_icode };

bool E_bubble =
	# Mispredicted branch
	(E_icode == IJXX && (
	(E_valC < E_valA && !e_Cnd) || 
	(E_valC > E_valA && e_Cnd))) ||
	# Conditions for a load/use hazard
	E_icode in { IMRMOVQ, IPOPQ } &&
	 E_dstM in { d_srcA, d_srcB};
```
> 这里不考虑 E_valC == E_valA 的情况,因为当二者相等时结果一致,根据上面的逻辑输出为 0 即不插入 bubble 正好符合我们的预期

最后便是预判错误如何重新取指的逻辑修改了

我们知道取指的逻辑是
```asm
word f_pc = [
	# Mispredicted branch.  Fetch at incremented PC
	M_icode == IJXX && !M_Cnd : M_valA;
	# Completion of RET instruction
	W_icode == IRET : W_valM;
	# Default: Use predicted value of PC
	1 : F_predPC;
];
```

第一个分支是预测错误的情况,但是目前预测错误的逻辑并不正确,所以我们需要修改

```asm
word f_pc = [
	# Mispredicted branch.  Fetch at incremented PC
	M_icode == IJXX && M_valE < M_valA && !M_Cnd : M_valA;
	M_icode == IJXX && M_valE > M_valA && M_Cnd : M_valE;
	# Completion of RET instruction
	W_icode == IRET : W_valM;
	# Default: Use predicted value of PC
	1 : F_predPC;
];
```

当实际不跳的时候 f_pc = M_valA  
当实际跳的时候 f_pc = M_valE

这样取指逻辑就闭环了

但是注意这里 M_valE 并没有直接逻辑能进行赋值,所以我们需要修改 aluA 和 aluB 的逻辑,让 M_valE = E_valC

> `aluA` `aluB` 是传给 ALU 的直接值,让 ALU 使用默认的加法对两值相加,返回给 M_valE 从而实现我们的逻辑

像这样
```asm
## Select input A to ALU
word aluA = [
	E_icode in { IRRMOVQ, IOPQ } : E_valA;
	E_icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IJXX } : E_valC;
	E_icode in { ICALL, IPUSHQ } : -8;
	E_icode in { IRET, IPOPQ } : 8;
	# Other instructions don't need ALU
];

## Select input B to ALU
word aluB = [
	E_icode in { IRMMOVQ, IMRMOVQ, IOPQ, ICALL, 
		     IPUSHQ, IRET, IPOPQ } : E_valB;
	E_icode in { IRRMOVQ, IIRMOVQ, IJXX } : 0;
	# Other instructions don't need ALU
];

## Set the ALU function
word alufun = [
	E_icode == IOPQ : E_ifun;
	1 : ALUADD;
];
```

至此这部分的优化就完成了

我们先来测试下现阶段的优化效率吧

#### 优化程度检测

在 /sim/pipe 下执行
```bash
make drivers
make -B psim VERSION=full GUIMODE= TKINC= TKLIBS= \
  CFLAGS='-Wall -O2 -std=gnu17 -fcommon'

# 先用 PIPE 跑两个示例,检查 %rax 分别是 2 和 0x1f
./psim -t sdriver.yo
./psim -t ldriver.yo

# 1. 用 YIS 跑短示例
../misc/yis sdriver.yo

# 2. 用 YIS 检查 ncopy 在多种长度下是否正确
./correctness.pl

# 3. 用示例程序检查修改后的 PIPE
make -C ../y86-code testpsim

# 4. 对 PIPE 跑指令回归测试
make -C ../ptest test

# 5. 用修改后的 PIPE 检查 ncopy 在多种长度下是否正确
./correctness.pl -p

# 正确性通过后，再测性能
./benchmark.pl
```

正常情况下正确性测试都是成功,并且最终性能测试有如下数据
```txt
Average CPE	9.17
Score	26.5/60.0
```

不过我们的合格要求是平均低于 9.0s 所以我们还需要继续优化

### 综合优化

不知道各位还记不记得我们在 partB 写的 iaddq 指令

我们若是能用 iaddq 指令把汇编里面的立即数计算给替换(而不是用个寄存器存常量)也能提高性能

所以我们开始吧

> 由于除了立即数加法,我们还用了立即数减法,不过我们可以通过 $-2 的立即数形式来实现,不用单独写指令

先把 ncopy.ys 的汇编进行修改
```asm
# You can modify this portion
	# Loop header
	xorq %rax,%rax  # count = 0;
	andq %rdx,%rdx	# len <= 0?
	jle Done		# if so, goto Done:

	iaddq $-2, %rdx # len < 2?
	jl Single		# if so, goto Single:

Loop:
	mrmovq (%rdi), %r10	   	# read val1 from src...
	mrmovq 8(%rdi), %r11   	# read val2 from src...,同时填充上条指令取指的空档
	rmmovq %r10, (%rsi)    	# ...and store val1 to dst,同时填充上条指令取指的空档
	rmmovq %r11, 8(%rsi)   	# ...and store val2 to dst

	andq %r10, %r10		# val1 <= 0?
	jle NposVal1		# if so, goto NposVal1:

	iaddq $1, %rax		# count++
NposVal1:
	andq %r11, %r11		# val2 <= 0?
	jle NposVal2		# if so, goto NposVal2:

	iaddq $1, %rax		# count++
NposVal2:
	iaddq $16, %rdi		# src += 2
	iaddq $16, %rsi		# dst += 2
	iaddq $-2, %rdx		# len >= 2?
	jge Loop			# if so, goto Loop:
Single:
	iaddq $2, %rdx		# len += 2,恢复真正的长度值
	je Done		    	# if len == 0, goto Done:

	mrmovq (%rdi), %r10	# read val from src...
	rmmovq %r10, (%rsi)	# ...and store it to dst
	andq %r10, %r10		# val <= 0?
	jle Done		    # if so, goto Done:
	iaddq $1, %rax		# count++

```

像这样

随即修改 pipe-full.hcl 部分的内容增加新的指令 iaddq  
这些内容需要修改
```asm
# 取指阶段

# Is instruction valid?
bool instr_valid = f_icode in 
	{ INOP, IHALT, IRRMOVQ, IIRMOVQ, IRMMOVQ, IMRMOVQ,
	  IOPQ, IJXX, ICALL, IRET, IPUSHQ, IPOPQ, IIADDQ };

# Does fetched instruction require a regid byte?
bool need_regids =
	f_icode in { IRRMOVQ, IOPQ, IPUSHQ, IPOPQ, 
		     IIRMOVQ, IRMMOVQ, IMRMOVQ, IIADDQ };

# Does fetched instruction require a constant word?
bool need_valC =
	f_icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IJXX, ICALL, IIADDQ };

# 译码阶段

## What register should be used as the B source?
word d_srcB = [
	D_icode in { IOPQ, IRMMOVQ, IMRMOVQ, IIADDQ } : D_rB;
	D_icode in { IPUSHQ, IPOPQ, ICALL, IRET } : RRSP;
	1 : RNONE;  # Don't need register
];

## What register should be used as the E destination?
word d_dstE = [
	D_icode in { IRRMOVQ, IIRMOVQ, IOPQ, IIADDQ } : D_rB;
	D_icode in { IPUSHQ, IPOPQ, ICALL, IRET } : RRSP;
	1 : RNONE;  # Don't write any register
];

# 执行阶段

## Select input A to ALU
word aluA = [
	E_icode in { IRRMOVQ, IOPQ } : E_valA;
	E_icode in { IIRMOVQ, IRMMOVQ, IMRMOVQ, IJXX, IIADDQ } : E_valC;
	E_icode in { ICALL, IPUSHQ } : -8;
	E_icode in { IRET, IPOPQ } : 8;
	# Other instructions don't need ALU
];

## Select input B to ALU
word aluB = [
	E_icode in { IRMMOVQ, IMRMOVQ, IOPQ, ICALL, 
		     IPUSHQ, IRET, IPOPQ, IIADDQ } : E_valB;
	E_icode in { IRRMOVQ, IIRMOVQ, IJXX } : 0;
	# Other instructions don't need ALU
];

## Should the condition codes be updated?
bool set_cc = E_icode in {IOPQ, IIADDQ } &&
	# State changes only during normal operation
	!m_stat in { SADR, SINS, SHLT } && !W_stat in { SADR, SINS, SHLT };

```

全部修改完后我们马上测试下

可以得到测试结果
```txt
Average CPE	8.95
Score	31.0/60.0
```

终于!!!

至此,恭喜你通过了 architecture-lab 的内容,当然这个优化并不是满分答案,但是至少合格了~~~除非你还想优化~~~