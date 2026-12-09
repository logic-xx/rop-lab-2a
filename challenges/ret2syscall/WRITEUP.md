# ret2syscall 实验记录

## 题目目标

程序没有直接可用的 `system()`，题目也不允许把 shellcode 放在输入中执行。本题用 ROP gadget 依次设置 32 位 Linux 系统调用参数，再执行 `int 0x80` 请求内核创建 shell。

## 样本与保护

- 样本来源、上游提交及 SHA-256 见同目录 `SOURCE.txt`。原始二进制留在本地并由 `.gitignore` 排除。
- 本地 `file` 确认样本为 i386 静态链接 ELF；`checksec` 显示 Partial RELRO、无 Canary、NX 开启、No PIE。
- `main` 对 100 字节栈缓冲区调用 `gets`。GDB 在 `ret` 指令前观察到保存返回地址被覆盖为 cyclic 标记 `0x62616164`；pwntools `cyclic_find(0x62616164)` 得出偏移为 112 字节。
- ROPgadget 实测关键地址：`pop eax; ret` 为 `0x080bb196`；`pop edx; pop ecx; pop ebx; ret` 为 `0x0806eb90`；`int 0x80` 为 `0x08049421`。`/bin/sh` 字符串位于 `0x080be408`。

## 利用链

32 位 Linux 的 `execve` 系统调用号为 11。ROP 链先把 `0xb` 放入 `eax`，再把空指针放入 `edx` 和 `ecx`，把 `"/bin/sh"` 地址放入 `ebx`，最后执行 `int 0x80`。内核据此执行 `execve("/bin/sh", NULL, NULL)`。

覆盖布局为：112 字节填充、`pop eax; ret`、系统调用号、三寄存器弹栈 gadget、`edx`、`ecx`、`ebx` 参数、`int 0x80` 地址。

## 本地结果

`exploit.py` 使用 pwntools 启动本地样本，并在 shell 中执行 `echo RET2SYSCALL_OK`。实际输出包含 `RET2SYSCALL_OK`，pwntools 显示进程以退出码 0 结束。

![ret2syscall 本地运行成功，输出 RET2SYSCALL_OK](../../docs/images/ret2syscall-01-success.png)

## 复现限制

本题使用固定地址依赖样本保持 No PIE，gadget 地址仅适用于该二进制。脚本只面向本地课程样本，不适用于其他程序。
