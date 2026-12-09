# ret2shellcode 实验记录

> 当前为过程稿。样本、偏移、运行时映射和本机改造后的利用结果已在 WSL 本地验证；成功运行截图仍待补充。

## 题目目标

理解程序将输入复制到可执行数据区的过程，并分析如何让函数返回到该区域。与 `ret2text` 复用程序已有代码不同，这题的目标是执行输入中携带的机器码。

## 样本

- 来源、上游提交和 SHA-256 见同目录的 `SOURCE.txt`。
- WSL 的 `sha256sum` 与来源记录一致；`file` 确认样本为动态链接 i386 ELF，带调试信息且未剥离符号。
- `pwn checksec` 显示 Partial RELRO、无 Canary、No PIE、Stack Executable 和 RWX segment，并显示 `NX enabled on new kernels`。结合程序头和运行时映射后确认：本机栈可执行，`buf2` 所在数据页不可执行。
- 课程课件第 27～30 页展示该题的分析、覆盖布局、脚本和运行结果。课件给出的参考条件包括 i386、无 Canary、NX disabled、No PIE 和 RWX segment；本机工具的 NX 描述需要结合 ELF 程序头解释。
- WSL 的 `nm` 确认 `buf2` 位于 `0x0804a080`。本地 `readelf -lW` 显示承载 `.bss` 的 `LOAD` 从 `0x08049f08` 开始，大小 `0x1dc`，权限为 `RW`；`GNU_STACK` 的权限为 `RWE`。
- GDB `info proc mappings` 实测 `0x0804a000-0x0804b000` 权限为 `rw-p`，`buf2` 落在该不可执行映射中；`[stack]` 映射权限为 `rwxp`。这与课件将 shellcode 放在 `buf2` 并跳转过去的环境假设不一致，因此本机复现改为跳回输入所在栈缓冲区，并在报告中说明环境差异。
- 本地 `main` 反汇编确认：`gets` 接收栈上 `esp+0x1c` 地址；随后 `strncpy` 的目标是 `0x0804a080`，长度参数为 `0x64`；函数尾部为 `leave; ret`。GDB 动态测得偏移 112 字节，利用脚本已验证成功。
- 通过 GDB 附加到实际由 pwntools 启动、正阻塞在 `gets` 的子进程，读取 `&buf=0xffffdd9c`；保存返回地址与缓冲区相距 112 字节。该地址依赖关闭 ASLR、精简环境变量及当前启动方式，只适用于本机复现实验。
- 由于 `buf2` 的运行时映射不可执行，本机脚本改为把 i386 shellcode 放入 `gets` 读取的栈缓冲区，并将返回地址改写为该缓冲区地址。此路径利用本机 `[stack]` 的 `rwxp` 权限，不是课件中跳转到 `buf2` 的原始路径。
- `exploit.py` 在 WSL 的 pwntools 虚拟环境中运行成功，交互命令 `echo RET2SHELLCODE_OK` 输出 `RET2SHELLCODE_OK`，随后子进程以退出码 0 结束。此前错误栈地址 `0xffffdc7c` 导致 SIGSEGV，修正为实际子进程地址后成功。

## 当前截图证据

- ![本机段权限、buf2 地址和 main 反汇编](../../docs/images/ret2shellcode-01-disassembly-and-segments.png)
- ![GDB 中 buf2 与栈的实际映射权限](../../docs/images/ret2shellcode-02-runtime-mappings.png)
- ![本地脚本执行成功并输出 RET2SHELLCODE_OK](../../docs/images/ret2shellcode-03-successful-run.png)
- 原始题目二进制留在本地并由 `.gitignore` 排除，不随仓库提交。

## 待验证步骤

- 将本题分析和证据整理进课程总报告。
