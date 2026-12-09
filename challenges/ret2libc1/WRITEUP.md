# ret2libc1 实验记录

## 题目目标

利用栈溢出直接返回到程序的 `system@plt`，并按 32 位 cdecl 约定在栈上放置 `"/bin/sh"` 参数。

## 样本与分析

- 样本来源、上游提交及 SHA-256 见 `SOURCE.txt`；本地二进制由 Git 忽略。
- 样本为 i386 动态链接 ELF，Partial RELRO、无 Canary、NX 开启、No PIE。
- `main` 将栈上缓冲区传给 `gets`。GDB 在 `ret` 前观察到 cyclic 值 `0x62616164`，pwntools 计算偏移为 112 字节。
- `system@plt` 位于 `0x08048460`，只读字符串 `"/bin/sh"` 位于 `0x08048720`。

## 利用链

溢出后依次放置 112 字节填充、`system@plt`、占位返回地址 `0x42424242` 和 `"/bin/sh"` 地址。执行 `ret` 后，CPU 跳到 `system@plt`；函数按 cdecl 约定从栈上读取命令字符串指针。

## 本地结果

pwntools 脚本在本机靶场启动 `/bin/sh` 并执行 `echo RET2LIBC1_OK`，输出 `RET2LIBC1_OK`。发出 `exit` 后 `system` 返回到占位地址 `0x42424242`，进程以 SIGSEGV 结束。该异常发生在 shell 已执行验证命令之后，是因为本实验链没有安排有效的后续返回点。

![ret2libc1 本地运行成功，输出 RET2LIBC1_OK](../../docs/images/ret2libc1-01-success.png)

## 复现限制

脚本中的地址适用于该固定 No PIE 样本。它是本地课程练习，不适用于其他程序。
