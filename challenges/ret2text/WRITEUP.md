# ret2text 实验记录

> 当前为过程稿。`ret2text` 本地复现已成功，课程总报告、演示视频和提交包尚未完成。

## 实验目标

分析课程指定的 32 位 Linux `ret2text` 程序，理解栈输入、函数返回地址和程序已有代码之间的关系，并记录可复现的实验过程。

## 环境与样本

- 环境：Windows 11 上的 WSL2 Ubuntu 24.04.2 LTS，x86_64。
- Python 虚拟环境：`~/.venvs/rop2a`。
- pwntools：4.15.1；ROPgadget：7.7。
- 样本来源和 SHA-256：见本目录的 `SOURCE.txt`。原始练习程序按仓库忽略规则保留在本地，不随仓库提交。

## 静态检查

`file ret2text` 将样本识别为 i386 32 位小端 ELF，动态链接，包含调试信息且未剥离符号。`pwn checksec ./ret2text` 的结果为 Partial RELRO、未启用 Canary、启用 NX、未启用 PIE。

`main` 在 `0x080486ae` 调用 `gets@plt`。调用前的指令 `lea eax,[esp+0x1c]` 取得栈上输入缓冲区地址，随后把该地址作为 `gets` 的参数。`gets` 不接收缓冲区长度，因此输入长度不受该调用限制。函数结尾依次执行 `leave` 和 `ret`。

`secure` 函数包含随机数比较，并在比较通过的分支调用 `system`。根据本地 ELF 的只读字符串检查，该命令字符串为 `/bin/sh`。

对候选地址 `0x0804863a` 单独反汇编，确认它先把 `0x08048763` 写入栈作为参数，再调用 `system@plt`。GDB 的 `x/s 0x08048763` 实测显示该地址内容为 `/bin/sh`。该地址位于 `secure` 的比较分支之后，直接进入会跳过此前的随机数判断。

## 动态观察

在 `main` 的 `call gets@plt` 指令（`0x080486ae`）前设置断点。一次运行中 GDB 显示：

```text
esp = 0xffffca90
ebp = 0xffffcb18
eip = 0x080486ae
```

由缓冲区表达式 `esp+0x1c` 得到起点 `0xffffcaac`。保存的返回地址位置为 `ebp+4 = 0xffffcb1c`，二者相距 `0x70`，即 112 字节。GDB 表达式复核得到相同结果。该距离是本样本、该调用点的栈布局测量值。

在 `gets` 执行前，`x/8wx $esp+0x1c` 显示了缓冲区区域原有的栈数据；这些数值是未初始化内容，不作为实验输入或稳定结果。

使用普通输入 `hello` 后，GDB 在缓冲区起点观察到字符串 `hello`，程序随后打印：

```text
Maybe I will tell you next time!
```

程序正常退出。这验证了普通输入路径。

在 `leave`（`0x080486c4`）前，GDB 观察到 `ebp = 0xffffcb18`，`$ebp` 处的旧帧指针为 `0`，`$ebp+4` 处的返回地址为 `0xf7da9c75`。单步执行 `leave` 后，`esp` 变为 `0xffffcb1c`、`ebp` 变为 `0`、`eip` 变为 `0x080486c5`。此时 `ret` 前的栈顶值为 `0xf7da9c75`。单步执行 `ret` 后，GDB 停在 `/lib32/libc.so.6` 的 `0xf7da9c75`，`esp` 增加 4 字节。这验证了普通执行路径中的函数返回过程。

随后创建仅用于本地受控验证的临时输入，内容为 120 个 `A` 和换行符，并通过 GDB 的标准输入重定向运行程序。在 `ret`（`0x080486c5`）执行前断下，`x/wx $esp` 显示：

```text
0xffffcb1c: 0x41414141
```

这表明输入已经覆盖 `ret` 将从栈顶读取的 4 字节返回地址。它验证了返回地址可被输入影响，以及此前测得的偏移与运行时行为相符。

随后在断点处单步执行 `ret`，GDB 显示当前指令地址为 `0x41414141`。这确认 `ret` 已把被覆盖的栈顶值装入指令指针。单步返回到该地址时进程尚未尝试执行其指令，故这条输出本身不是段错误报告。使用 `x/i $eip` 检查时，GDB 报告无法访问 `0x41414141`，与该标记值不是本进程中的有效代码地址相符。

栈地址及 libc 地址属于本次调试观测，重新运行时可能变化；程序未启用 PIE 的结论针对主程序映像。

## 本地复现

在本目录的 `exploit.py` 中，脚本使用 112 字节填充并把返回位置指向 `0x0804863a`，随后通过 pwntools 启动本地样本并进入交互模式。用户运行脚本后，在交互会话中执行 `echo RET2TEXT_OK`，终端返回 `RET2TEXT_OK`，再输入 `exit` 结束会话。该结果确认本地样本的控制流进入了 `/bin/sh`，本题 `ret2text` 复现成功。

## 截图证据

以下终端截图保存在 `docs/images/`，可用于课程总报告：

- ![程序保护信息和关键反汇编](../../docs/images/ret2text-01-protections-and-disassembly.png)
- ![GDB 偏移测量和返回地址覆盖](../../docs/images/ret2text-02-gdb-offset-and-overwrite.png)
- ![本地 shell 交互成功](../../docs/images/ret2text-03-successful-shell.png)
- ![目标字符串为 /bin/sh](../../docs/images/ret2text-04-bin-sh-string.png)

## 当前结论与后续工作

已完成环境检查、静态分析、偏移测量、普通输入下的函数返回观察、返回地址覆盖验证，以及跳转到程序已有代码后进入 shell 的本地复现。报告还需补充整理后的关键截图，并纳入课程总报告。
