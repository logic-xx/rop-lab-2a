# ret2libc2 实验记录

## 题目目标

二进制中没有 `"/bin/sh"` 字符串。先用 ROP 调用 `gets(buf2)` 把字符串写入可读写的全局数据区，再调用 `system(buf2)`。

## 样本与分析

- 样本来源、上游提交及 SHA-256 见 `SOURCE.txt`；二进制由 Git 忽略。
- 样本为 i386 动态链接 ELF，Partial RELRO、无 Canary、NX 开启、No PIE。
- `main` 的 `gets` 存在栈溢出。GDB 在 `ret` 前看到 cyclic 值 `0x62616164`；pwntools 计算偏移为 112 字节。
- ROPgadget 确认 `gets@plt=0x08048460`、`system@plt=0x08048490`、`pop ebx; ret=0x0804843d`。全程序搜索未找到 `"/bin/sh"`。
- `buf2` 位于 `0x0804a080`，映射可写；它只保存字符串，不需要执行权限。

## 利用链

溢出后返回 `gets@plt`，将其返回地址设为 `pop ebx; ret`，把 `buf2` 作为 `gets` 参数。随后 gadget 将 `buf2` 装入 `ebx` 并返回到 `system@plt`，其栈参数同样指向 `buf2`。脚本先发送第一阶段 ROP 链，再发送第二阶段字符串 `/bin/sh`。

## 本地结果

脚本在 shell 中执行 `echo RET2LIBC2_OK`，输出 `RET2LIBC2_OK`。退出 shell 后 `system` 返回到链中的 `0xdeadbeef`，进程以 SIGSEGV 结束；该占位返回地址发生在验证命令执行之后。

![ret2libc2 本地运行成功，输出 RET2LIBC2_OK](../../docs/images/ret2libc2-01-success.png)

## 复现限制

所有地址来自该固定 No PIE 样本，只用于本地课程练习。
