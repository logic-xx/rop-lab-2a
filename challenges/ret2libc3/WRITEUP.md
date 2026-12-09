# ret2libc3 实验记录

## 题目目标

二进制本身既没有 `system()` 也没有 `"/bin/sh"`。分两阶段利用：先通过 `puts` 输出 GOT 中已解析的 `__libc_start_main` 地址并返回 `main`；再根据本机 libc 的符号相对偏移计算 `system` 和 `"/bin/sh"` 的运行地址。

## 样本与环境

- 二进制及随题 libc 的来源、上游提交和 SHA-256 见 `SOURCE.txt`。两者都留在本地并由 Git 忽略。
- 靶场二进制为 i386 动态链接 ELF，Partial RELRO、无 Canary、NX 开启、No PIE。
- 本机 32 位运行库为 `/lib32/libc.so.6`。随题旧版 `libc.so` 在当前 WSL 动态加载器下启动时触发 `_dl_call_libc_early_init` 断言，因此脚本使用当前运行环境实际加载的 libc，并依靠地址泄露计算绝对地址。
- GDB 的两阶段输入实验确认：第一阶段覆盖偏移为 112 字节；返回 `main` 后第二次覆盖偏移为 104 字节。

## 利用步骤

第一阶段将返回地址改为 `puts@plt`，后接 `main` 和 `__libc_start_main@got`。`puts` 输出该 GOT 项保存的运行时函数指针，然后程序回到 `main` 等待第二次输入。脚本从输出取出 4 字节地址，以本机 libc 中 `__libc_start_main` 的符号偏移相减得到 libc 基址。

第二阶段使用 104 字节填充、计算出的 `system` 地址、占位返回地址和本机 libc 内 `"/bin/sh"` 字符串地址。这样在不依赖固定 libc 基址的情况下启动 shell。

## 本地结果

脚本在两次独立运行中都泄露到不同的 libc 基址，并正确执行 `echo RET2LIBC3_OK`。退出 shell 后 `system` 返回至 `0xdeadbeef`，进程随即 SIGSEGV；验证命令在该返回之前已成功执行。

![ret2libc3 本地运行成功，泄露 libc 地址并输出 RET2LIBC3_OK](../../docs/images/ret2libc3-01-success.png)

## 复现限制

`/lib32/libc.so.6` 的符号偏移取决于当前 WSL 系统库版本；更换环境时脚本必须使用目标环境实际加载的 libc。该脚本和地址计算只面向本地课程样本。
