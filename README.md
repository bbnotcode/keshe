# 虚拟磁盘与文件系统模拟

在命令行里创建模拟分区、查看目录项，观察文件名、类型、大小和更新时间如何变化。程序的入口、数据结构和命令实现都在 [test.cpp](./test.cpp)。

## 编译与运行

在仓库根目录执行以下命令。源码使用中文编码，先用 `iconv` 生成 UTF-8 副本，再由 Clang 编译。编译参数补上了源码使用的 `std::remove` 和 `memset` 所需的头文件。

```sh
iconv -f GB18030 -t UTF-8 test.cpp > test.utf8.cpp
clang++ -std=c++17 -include algorithm -include cstring test.utf8.cpp -o disk-demo
./disk-demo
```

## 创建第一个文件

看到提示符 `>` 后，逐行输入以下命令。

```text
InitDisk 16M,32M
Dir
Create note.txt
Dir
exit
```

第一次执行 `Dir` 会把当前目录设为第一个分区的根目录。第二次执行时，列表中会多出一行 `note.txt`，类型为“文件”。请保留第一次 `Dir`，否则 `Create` 会访问尚未初始化的目录指针。

## 命令与实现

| 操作 | 命令 | 使用说明 |
| --- | --- | --- |
| 查看帮助、退出 | `help`、`exit` | 命令区分大小写，退出用小写 |
| 初始化分区 | `InitDisk 16M,32M` | 容量用英文逗号连接，中间不加空格或盘符 |
| 管理目录 | `MkDir`、`DelDir`、`Dir`、`ChgDir`、`TreeDir`、`MoveDir` | 可从 `Directory` 和 `DirItem` 看目录项的组织方式 |
| 操作文件 | `Create`、`Copy`、`Delete`、`Write`、`Read`、`Export` | `Write` 以单独一行 `EOF` 结束内容输入 |

当前版本适合做单次会话实验。`InitDisk` 填充的是 `diskPartitions`，而 `ChgDisk` 和 `ShowDisk` 查找的是另一份列表 `partitions`，所以可能提示分区不存在。主循环也没有设置磁盘数据文件路径或在退出时保存分区，文件内容读写和重启恢复尚未打通。
