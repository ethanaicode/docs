# Linux

> Linux 的知识是非常多的，不同版本的系统也有差异，一篇文章肯定是不够的。
>
> 这里包含常用的知识，更多内容可以结合使用需求及公司场景进行学习和使用。

## Linux 命令速查表

### 基础命令

- **ls**: 列出目录及文件名

  `-l` 长信息，可以查看权限等信息

  `-h` 人性化显示文件大小（可以结合上一条使用）

  `-a` 显示所有文件，包括隐藏文件

  `-F` 区分文件和目录（目录后面加`/`）
  - `/` 目录

  - `@` 符号链接文件（symbolic link）

    **注意**：在 MacOS 中，`@` 表示包含额外属性的文件，`*` 表示可执行文件

  - `*` 可执行文件（executable）

  - `=` 套接字文件（socket）

  - `|` 管道文件（FIFO）

  `-r` 反序显示

  `-R` 递归显示

  `-t` 按时间排序

  `-S` 按文件大小排序

  `-d` 显示目录属性而非目录内容

  `-i` 显示文件的 inode 号

  `-n` 显示 UID 和 GID

  `--color=auto` 颜色显示

- **cd**: 切换目录

  `-` 返回上一次所在的目录

- **pwd**: 显示目前的目录

  `pwd -P` 显示物理路径（不包含符号链接，可以获取到真实路径）

- **touch**: 创建文件

- **mkdir**: 创建一个新的目录

  `-p` 可以创建多级目录

  `-m` 可以指定权限

- **rmdir**: 删除一个空的目录

- **cp**: 复制文件或目录

  `-r` 递归复制（复制目录时推荐加上）

  `-a` 相当于`-dpR`，保留文件属性，递归复制

- **mv**: 移动文件与目录，或修改文件与目录的名称

  `-f` 强制覆盖（默认）

  `-n` 不覆盖已有文件

  `-i` 交互式操作，移动前会询问是否覆盖

- **rm**: 删除文件

  `-r` 可以删除目录

- **chmod -R 775 filename**: 更改文件或者目录权限为 775

  `-R` 表示递归，可以同时修改文件夹及子文件夹和文件

- **chown -R USER:GROUP filename**: 更改文件或者目录的所有者和所属组

  `chown -R $USER:$USER filename` 可以快速修改所有者和所属组为当前用户

- **chattr**: 修改文件属性

  `+/-/=` 添加/删除/设定属性(忽略当前属性)

  `+i` 设置文件为只读

  `+a` 设置文件只能追加内容

- **ln**: <u>创建链接文件</u>

  `-s` 创建软链接（类似于 Windows 的快捷方式）

  _默认情况是硬链接，硬链接是指多个文件指向同一个 inode，删除一个文件不会影响其他文件，但是删除 inode 会影响所有文件_

  `-i` 交互式操作，如果目标文件已存在，会询问是否覆盖

  `-n` 如果目标文件已存在，不覆盖（默认）

  `-f` 强制创建

  如: `ln -s /path/to/file /path/to/link` 创建软链接

  **注意**: 最后的参数是链接文件名，也就是快捷方式的位置及名称

- **alias**: 设置别名

  `alias ll='ls -l'` 设置别名

  `unalias ll` 取消别名

  默认只在当前 shell 会话中生效，想要全局生效可以修改 `~/.bashrc` 或者 `~/.zshrc` 文件

- **ldd**: 查看动态链接库依赖

  `ldd redis.so` 查看 redis.so 的依赖库

### 命令行符号

- **>**: 重定向输出

  `command > filename` 将命令的输出重定向到文件

  `command >> filename` 将命令的输出追加到文件

- **<**: 重定向输入

  `command < filename` 将文件内容作为命令的输入

- **|**: 管道符号

  `command1 | command2` 将 command1 的输出作为 command2 的输入

- **xargs**: <u>将标准输入转换为命令行参数</u>（不接收标准输入的命令需要用到）

  `command | xargs command2` 将 command 的输出作为 command2 的参数

  `-n` 指定参数个数

  `-I` 指定替换字符串

  **注意**: xargs 默认是以空格作为分隔符，如果文件名中有空格，可能会出现问题

- **&**: 后台运行

  `command &` 将命令放到后台运行

- **&&**: 逻辑与

  `command1 && command2` 只有当 command1 执行成功后，才会执行 command2

- **||**: 逻辑或

  `command1 || command2` 只有当 command1 执行失败后，才会执行 command2

- **;**: 命令分隔符

  `command1; command2` 依次执行 command1 和 command2

- **$**: 变量

  `$variable` 表示变量的值

- **\***: 通配符

  `*` 表示任意字符，`?` 表示一个字符，`[]` 表示范围

- **\\**: 转义字符

  `\` 可以转义特殊字符

- **^**: 行首

  `^` 表示行首，`^filename` 表示以 filename 开头的行

- **$**: 行尾

  `$` 表示行尾，`filename$` 表示以 filename 结尾的行

- **[ ]**: 字符范围

  `[a-z]` 表示 a 到 z 的任意字符，`[0-9]` 表示 0 到 9 的任意字符

- **{ }**: 命令组合

  `{command1; command2}` 表示将 command1 和 command2 作为一个命令执行

- **( )**: 子 shell

  `(command1; command2)` 表示将 command1 和 command2 作为一个子 shell 执行

- **$()**: 命令替换

  `$(command)` 表示将 command 的输出作为命令执行

  如: `echo $(ls) > $(date +%Y%m%d_%H%M%S).txt` 将 ls 的输出（空格分割）写入以当前日期命名的文件中

### 文本处理

- **cat filename**: 查看文件内容

  **less filename**: 逐页查看文件内容(空格翻页，支持额外操作)

  **more filename**: 逐页查看文件内容(空格翻页)

  **head filename**: 查看文件头部内容

  **tail filename**: 查看文件尾部内容
  - `-n` 指定行数（如: `tail -n 10 filename`，查看文件尾部 10 行）

- **wc filename**: 统计文件的行数、字数、字符数

  `-l` 只显示行数

  `-w` 只显示字数

  `-c` 只显示字符数

- **cut**: 截取文件内容

  `-c` 截取字符

  `-f` 截取字段

  `-d` 指定分隔符

  如: `cut -d ':' -f2 filename` 截取文件的第二个字段

- **awk**: 文本处理工具(很强大的工具这里只列出一些常用的)

  `awk '{print $1}' filename` 打印文件的第一列

  `awk -F ':' '{print $1}' filename` 指定分隔符

  `awk '{print $1, $2}' filename` 打印多列

  `awk '{print $1 > "file1"}' filename` 输出到文件

  `awk '{print $1, $2 > "file1"}' filename` 输出多列到文件

  `awk '{print $1, $2 >> "file1"}' filename` 追加到文件

  `awk '{print $1, $2 | "command"}' filename` 输出到命令

  `awk '{print $1, $2 | "sort"}' filename` 输出到排序命令

  _文件名也可以放在开头，通过 `|` 管道符号传递给 `awk` 命令_

- **tee**: 将标准输入复制到标准输出和文件

  `-a` 追加到文件

  如: `ls | tee filename` 将 ls 命令的输出写入文件

### 文件相关

- **grep**: 操作文件内容（常用于查找文本内容）

  `-i` 忽略大小写

  `-r` <u>递归查找</u>

  `-n` <u>显示行号</u>

  `-l` <u>只显示文件名</u>

  `-v` 反向选择

  `-E` 扩展正则表达式(Expression)

  `-H` 显示文件名

  `-h` 不显示文件名

  `-o` 只显示匹配的内容

  `-c` 只显示匹配的行数

  `-A` 显示匹配行后的内容

  `-B` 显示匹配行前的内容

  `-C` 显示匹配行前后的内容

  可以参考本文 [《使用 grep 查找文本》](./linux#使用-grep-查找文本) 章节来了解更多用法

- **du**: 查看文件大小

  `-h` 以人类可读的格式显示大小（如 KB、MB、GB）

  `-d` <u>指定深度</u>(`--max-depth=N` 也可以)

  `-s` <u>显示每个目录和文件的总计</u>，而不是递归到子目录

  `-a` 显示所有文件大小

  `-c` 显示总大小(最后会多一个 Total 行)

  `-x` 限制在同一文件系统内显示大小

  **注意**: 目标参数 `.` 表示当前目录，`*` 表示所有文件和目录，`*/` 表示所有目录

  **推荐用法**: `du -shd 1 .` 显示当前目录下的文件和目录的大小

- **find**: 查找文件

  _find [搜索范围] [搜索条件] [操作]_

  `/` 表示搜索全部目录

  `.` 表示搜索当前目录

  `-type` 指定类型( `f`: 文件, `d`: 目录, `l`: 链接文件)

  `-name` 指定文件名（支持通配符`*`）

  `-xdev` 不跨越文件系统（仅在当前挂在的文件系统中查找）

  `-iname` 忽略大小写

  `-user` 指定所有者

  `-group` 指定所属组

  `-mtime` <u>指定修改时间</u>

  如: `-mtime 7` 表示 7 天前修改的文件（注意: `+7` 表示 7 天<u>前之前</u>修改的文件，`-7` 表示 7 天<u>前之内</u>修改的文件）

  `-print` 显示搜索结果

  `-printf '%h\n'` 显示文件所在目录（`%h`表示文件路径的**head**，即去掉文件名的部分）

  `-empty` 搜索空文件或目录

  `-delete` <u>删除搜索结果</u>

  `-exec` <u>执行命令</u>，`{}` 代表搜索到的文件
  - 批量删除搜索结果也可以通过 `-exec rm -f {} +` 来实现

  - `+` 表示将所有搜索结果作为参数传递给命令（比 `\;` 更高效）

  - `\;` 表示每个搜索结果单独执行一次命令

  - 几乎所有支持 `-exec` 的命令都推荐使用 `+` 结尾来提升性能。

  `-ok` 与 `-exec` 类似，但是会询问是否执行

  `-maxdepth` 指定搜索深度

  `-mindepth` 指定搜索深度

  `-prune` 排除指定目录

  `-regex` 使用正则表达式搜索

  `-size` 指定文件大小

  `-perm` 指定权限

- **sort**: 排序文件内容

  `-n` 按数字排序

  `-h` 人性化排序（如: 1K < 1M < 1G）

  `-k` 指定列排序

  `-r` 逆序

  常用组合: `sort -nrk2 filename` 按第二列数字逆序排序

- **uniq**: 去重（推荐先用 sort 排序）

  `-c` 添加显示重复次数（会在内容前面显示次数）

  `-d` 只显示重复行

  `-u` 只显示不重复行

### 用户相关

- **id**: 查看用户 ID 和所属组 ID

  `-u` 查看用户 ID，后面可以指定用户名

  `-g` 查看所属组 ID，后面可以指定用户名

- **who**: 查看当前登录用户

  `-u` 显示详细信息

- **whoami**: 查看当前用户

- **exit**: 退出当前 shell(如果是最外层 shell，则退出登录)

- **useradd**: 添加用户

  `-g` 指定用户所属组

  `-G` 指定用户所属附加组

  `-m` 创建用户的家目录

  `-s` 指定用户 shell

  `-e` 指定用户过期时间

- **adduser FooName**: 添加新用户（更友好的方式）

  `--disabled-password` 创建用户但不设置密码

  `--gecos "Full Name"` 设置用户全名

  `--home /path/to/home` 指定用户家目录

  `--shell /bin/bash` 指定用户 shell

  `--ingroup groupname` 指定用户所属组

  **注意**: `adduser` 是一个更友好的脚本，通常会自动创建家目录并设置默认 shell，而 `useradd` 则是一个更底层的命令，需要手动指定更多参数。

- **passwd**: 修改密码(不指定用户名则修改当前用户，root密码修改也可以使用这个命令)

  `-d` 删除用户密码（用户无法登录）

  `-e` 过期用户密码（用户必须在下次登录时修改密码）

- **userdel**: 删除用户

  `-r` 删除用户的同时删除用户的家目录和邮件池（没有邮件池会报错，但不影响删除）

- **usermod**: 修改用户

  `-l` 修改用户名

  `-g` 修改用户所属组

  `-aG` 添加用户到附加组

  `-d` 修改用户家目录

  `-s` 修改用户 shell

  `-e` 修改用户过期时间

  如: `usermod -l newname oldname` 修改用户名

- **groupadd**: 添加组

  `-g` 指定组 ID

- **groupmod**: 修改组

  `-n` 修改组名

  `-g` 修改组 ID

- **groupdel**: 删除组

- **chsh**: 修改 shell

  `chsh -s /bin/bash` 修改 shell 为 bash

  `echo $SHELL` 查看当前 shell

- **users**: 查看当前登录系统的用户

- **su**: 切换用户

  `-l` 切换到 root 用户

- **sudo**: 以其他用户身份执行命令（默认是 root 用户）

  `-u` 以指定用户执行命令

  `-i` 以 root 用户启动 shell

  `-s` 以当前用户启动 shell，但是权限是 root

  `-l` 列出当前用户可以执行的命令

- **sh**: 启动 shell

  `-c` 执行命令

  有时候使用 `>>` 重定向会出现权限问题，可以使用 `sudo sh -c "command >> filename"` 来解决

- **getent**: 从系统数据库中获取条目（entry），例如用户、组、主机、服务等信息。

  `passwd` 获取用户个人信息(来自`/etc/passwd`)

  `group` 获取组信息(来自`/etc/group`)

  `shadow` 获取用户密码信息(来自`/etc/shadow`)

  > 注意: `getent` 命令可以获取系统数据库中的信息，而不仅仅是 `/etc/passwd`、`/etc/group` 和 `/etc/shadow` 文件中的信息。

### 系统运行状态

#### 查看系统信息

- `hostnamectl`: <u>显示系统的基本信息，包括主机名、操作系统、内核版本等</u>

- `uname -a`: 显示当前系统的内核版本和其他信息

- `cat /etc/*release`: 显示当前操作系统的版本信息

  `lsb_release -a` 也可以显示操作系统的版本信息（可能需要安装 `lsb-release` 包）

- `hostname`: 显示主机名

- `uptime`: 显示系统的运行时间、用户数量、负载平均值等

- `df -h`: <u>显示磁盘空间使用情况</u>

- `df -i`: <u>显示磁盘 inode 使用情况</u>

  **注意**：小文件过多会导致 inode 耗尽，无法创建文件，显示没有空间，即使磁盘还有剩余空间

#### 查看 CPU 运行情况

- `top`: <u>实时显示系统中各个进程的资源占用情况，包括 CPU 使用率、内存占用等</u>

- `htop`: 类似于 `top`，但是提供了更加友好的交互界面（推荐，[教程](https://www.shejibiji.com/archives/9635)）

- `btop`: 需要安装，类似于 `htop`，但是提供了更加美观的界面[GitHub](https://github.com/aristocratos/btop)

- `mpstat`: 显示多处理器系统中每个 CPU 的使用情况

- `sar`: 收集、报告系统活动情况，包括 CPU 使用率、内存使用率等

#### 查看内存使用情况

- `free -h`: <u>显示系统内存的空闲和已用情况</u>

- `vmstat`: 显示虚拟内存统计信息，包括内存、进程、IO 等

#### 查看网络情况

- `netstat`: <u>显示网络连接、路由表、接口统计等</u>

- `ss`: 类似于 `netstat`，用于获取套接字统计信息

- `nslookup`: 查询 DNS 服务器，获取域名对应的 IP 地址

#### 查看进程情况

- `ps`: 显示当前系统中的进程列表

  `ps aux` <u>显示所有进程的详细信息</u>

  `ps -ef` 显示所有进程的详细信息，包括父进程 ID

- `pstree`: 显示进程树，以树状结构展示进程之间的关系

- `pgrep`: 根据进程名或者其他条件查找进程 ID

- `kill`: 终止指定进程

- `killall`: 终止指定名称的所有进程

  更详细的使用可以看 --> [#进程管理](#进程管理)

### 防火墙及端口

- **firewall-cmd**: 防火墙管理工具

  `--zone=public`: 指定防火墙区域

  `--add-port=80/tcp`: 添加端口

  `--permanent`: 永久生效

  `--reload`: 重新加载防火墙配置

  `--list-ports`: 列出所有开放的端口

### 关机重启

- **shutdown**: 关机

  `shutdown -h now` 立即关机

  `shutdown -h 10` 10 分钟后关机

  `shutdown -r now` 立即重启

  `shutdown -r 10` 10 分钟后重启

  `shutdown -c` 取消关机

- **reboot**: 重启

- **halt**: 关机

- **sync**: 把内存中的数据同步到磁盘

  现在的系统一般不需要手动执行，系统会自动同步到磁盘

### 命令行历史

```bash
# 查看历史命令
history

# 执行历史命令
!n  # 执行历史命令中第 n 条命令

# 搜索历史命令
!string  # 执行历史命令中最后一条以 string 开头的命令

# 清空历史命令
history -c
# 将历史命令写入历史文件（默认是 ~/.bash_history）
# 如果修改了历史命令文件，需要执行这个命令来让修改生效
history -w

# 直接清空历史记录文件
> ~/.bash_history
```

如果是 `zsh`，历史命令文件是 `~/.zsh_history`，而且不支持 `history -c` 命令清空历史记录，需要手动清空文件：

```bash
# 清空历史命令文件
echo > ~/.zsh_history

# zsh 更多历史命令
  # 清空当前 Shell 的内存历史
  fc -p
  # 查看当前历史数量
  fc -l
```

> [!TIP]如何让单条命令不被记录
> 在命令前面加上空格，前提是 HISTCONTROL 环境变量包含了 `ignorespace` 或者 `ignoreboth`（默认情况下是包含的）。这样以空格开头的命令就不会被记录到历史中。

## 基础知识

### 你应该首先了解的

1. 文件名如果带空格，则需要通过双引号将文件名引起来（自己创建文件或目录时不推荐空格）。

   如: `rm “test case.py”`

2. `.`表示当前目录，`..` 表示上一级目录，`/`开头的路径表示根目录，`~`为用户目录。

3. `--` 表示后面的参数不再解析为选项，如: `rm -- -test`。

4. 你可以使用 `man [command]` 来查看各个命令的使用文档，

   如 : `man cp`

   如果你不是很确定命令的具体名称，可以使用 `apropos [keyword]` 来搜索相关的命令。

   也支持参数 `-k` 来寻找相关性高的命令。

### Linux 发行版选择

#### 发行版

- **Debian**：稳定、软件自由度高、更新慢但非常可靠。

- **Ubuntu**：（基于 Debian）用户友好、社区活跃、软件生态丰富。

  **LTS (长期支持版)** 5 年支持，适合服务器。**非 LTS** 更新更快，但支持周期只有 9 个月，适合体验新特性。

  如果用作企业服务器，一定要<u>选择 LTS 版本</u>，因为非 LTS 版本的支持周期太短，可能会导致软件包过时，甚至无法使用。

- **Red Hat**
  - **CentOS**：曾经是 RHEL 的免费克隆版，稳定、企业常用。但在 2020 年底宣布将不再提供 CentOS Linux 8 的更新支持，转而专注于 CentOS Stream。

  - **CentOS Stream**：现在已变为 “RHEL 的滚动预览版”，也就是说先发布在 CentOS Stream 上测试，之后才会发布到 RHEL 上。

  - **Rocky Linux / AlmaLinux**：社区版 RHEL 克隆，免费、和 RHEL 完全兼容。承接了 CentOS 的用户群体。

  - **RHEL (Red Hat Enterprise Linux)**：商业版，需要订阅支持，稳定、企业常用。适合企业服务器，提供商业支持和认证。

  - **Fedora**：Red Hat 社区版，激进实验性，更新快，适合开发者和桌面用户。

- **Arch Linux**：极度自由、滚动更新、最新版软件，但需要自己折腾。适合个人桌面、喜欢 DIY 的开发者。

- **openSUSE**：分为 Leap（稳定版）和 Tumbleweed（滚动版），配置工具 Yast 很强大。用于：桌面或部分企业服务器。

### 运维最佳实践

1. 不要使用 root 用户登录，可以使用普通用户登录后再切换到 root 用户。

   遵从最小权限原则，尽量不要直接赋予用户 root 权限，而是通过 `sudo` 管理

2. 不要在生产环境中直接编辑配置文件，可以先备份再修改。

3. 如果已经安装配置好了一台 Linux 服务器，之后的机器就可以直接克隆，不需要再次安装配置。

   克隆可以使用虚拟机的快照功能，也可以使用镜像文件。镜像文件可以使用 `dd` 命令，也可以使用 `rsync` 命令。

   dd 命令可以将整个硬盘克隆，rsync 命令可以将文件夹克隆。

4. 定期备份数据，可以使用 `rsync` 命令。`rsync` 命令可以增量备份，只备份修改过的文件。

### 文件目录

- **/etc**: 系统配置文件

  通常包括系统的配置文件和程序的配置文件

- **/var**: 系统运行时需要改变的文件

  通常包括日志文件、缓存文件、软件包文件等

- **/dev**: 设备文件目录

  通常包括硬盘、键盘、鼠标等设备文件

  Linux 会把所有硬件设备都映射为单独的文件，这样就可以通过文件的方式来操作硬件设备

- **/usr**: 用户程序目录

  通常包括用户安装的软件、用户的文件等

- **/bin**: 二进制文件目录，也就是可执行文件目录

  通常包括系统命令，如 ls、cp、mv 等

- **/proc**: 虚拟文件系统，它是系统内存的映射

  通常包括系统信息，如 CPU 信息、内存信息等

- **/mnt**: 挂载目录，通常包括挂载硬盘、U 盘等外部存储设备

- **/opt**: 可选目录，通常包括第三方软件，额外安装的软件可以放在这里

### 常用的文件

#### 配置文件

- **/etc/hosts**: 主机名和 IP 地址映射文件

- **/etc/sysctl.conf**: 内核参数配置文件

- **/etc/reslov.conf**: DNS 配置文件

- **/etc/sysconfig/network-scripts/ifcfg-eth0**: 网络配置文件

- **/etc/cron.allow[/deny]**: 允许/拒绝用户使用 crontab 命令（每行一个账号名称）

#### 敏感文件

- **/etc/passwd**: 用户信息文件

- **/etc/group**: 组信息文件

- **/etc/shadow**: 用户密码文件

- **/etc/sudoers**: sudo 配置文件，用于查看哪些用户可以使用 sudo 命令

- **/etc/crontab[cron.d]**: 定时任务配置文件

#### 日志文件

- **/var/log/secure**: 安全日志文件，如 SSH 登录日志

- **/var/log/messages**: 系统消息日志文件

- **/var/log/kern.log**: 内核日志文件，如硬件故障日志

- **/var/log/maillog**: 邮件日志文件

- **/var/log/syslog**: 系统日志文件

- **/var/log/cron**: 计划任务日志文件（cron 日志）

- **/var/log/boot.log**: 启动日志文件

- **/var/log/access.log**: Web 访问日志文件，如 Nginx 访问日志

- **/var/log/error.log**: Web 错误日志文件

- **/root[~]/.bash_history**: 用户历史命令记录文件，记录用户执行过的命令

### 系统启动需要加载的配置文件

> 主要包括 bash 的配置文件，环境变量配置文件，以及脚本文件等。
>
> 修改环境变量配置后，需要用 `source /PATH/TO/CONFIG_FILE` 来重新加载配置使其生效

--> /root/.bash_profile --> /root/.bashrc

--> /etc/profile --> /etc/bashrc

--> ~~/etc/rc.local (/etc/rc.d/rc.local) --> /etc/profile.d/\*.sh~~

_开机启动自动执行的脚本文件夹，不推荐使用，可以通过创建服务实现_

--> /etc/sysconfig/i18n

--> <u>~/.bash_profile</u> --> <u>~/.bashrc</u>

**注意**: 如果是 `zsh`，那么配置文件为 `~/.zshrc`。

**`.bash_profile` 和 `.bashrc` 的区别**

- `.bash_profile` 是登录 shell 执行的配置文件，只有在登录 shell 时才会执行。

- `.bashrc` 是交互式 shell 执行的配置文件，每次打开新的终端时都会执行。

### 常用的网络服务目录

> 这里只列出系统默认的服务目录，实际情况可能会有所不同

- PHP 配置: /etc/php.ini

- PHP-FPM 配置目录: /etc/php-fpm.d/

- MySQL 配置: /etc/my.cnf

- Nginx 配置: /etc/nginx/

- Apache 配置目录: /etc/apache2/

  Apache 默认网站目录: /var/www/html/

  可以通过配置文件 httpd.conf 中 DocumentRoot 来修改

### ls -l 长目录结果代表的意思

下面是 `ls -l` 命令输出的示例:

```bash
-rw-r--r-- 1 user group 4096 May  1 10:00 file.txt
drwxr-xr-x 2 user group 4096 May  1 09:59 directory
```

现在让我们逐个解释每列的含义:

1. 第一列: 文件权限和文件类型
   - 第一个字符:
     - `-` 表示这是一个普通文件。
     - `d` 表示这是一个目录。
     - `l` 表示这是一个符号链接。
     - `c` 表示这是一个字符设备文件。
     - `b` 表示这是一个块设备文件。
     - `s` 表示这是一个套接字文件。
     - `p` 表示这是一个命名管道。
   - 后续的九个字符（每三个一组）表示文件的权限，分别代表了文件所有者、文件所属组和其他用户的读、写和执行权限。
2. 第二列: 硬链接数
   - 表示指向此文件或目录的硬链接的数量。
3. 第三列: 文件所有者
   - 表示此文件或目录的所有者。
4. 第四列: 文件所属组
   - 表示此文件或目录所属的组。
5. 第五列: 文件大小（以字节为单位）
   - 对于目录来说，这个字段一般没有实际意义，因为目录大小并不代表其中包含的文件大小总和。
6. 第六列至第八列: 最后修改的日期和时间
   - 表示文件或目录最后一次修改的日期和时间。
7. 最后一列: 文件或目录的名称

### Shell 中的变量

Shell 中的变量分为系统变量、环境变量和用户自定义变量。

#### 环境变量

Shell 包含一些预定义的环境变量，用于存储系统和用户环境的信息。以下是一些常用的环境变量:

- `$HOME`: 当前用户的主目录路径。

- `$PATH`: 执行命令的搜索路径。当你输入一个命令时，系统会在这些路径下搜索可执行文件。

- `$PWD`: 当前工作目录的路径。

- `$USER`: 当前用户名。

- `$SHELL`: 当前使用的 shell 的路径。

  `$0` 表示当前 shell 的名称。

  `$BASH_VERSION` 表示当前 bash 的版本。

  `$ZSH_VERSION` 表示当前 zsh 的版本。

- `$TERM`: 当前终端的类型。

- `$LANG`: 当前语言环境设置。

- `$OSTYPE`: 当前操作系统的类型。

#### 其它变量

- `$SSL_CERT_FILE`: SSL 证书文件路径。

- `$REQUESTS_CA_BUNDLE`: CA 证书文件路径。

#### 查看环境变量

如果要查看某个环境变量的值，可以使用`echo`命令。

```bash
echo $VARIABLE_NAME
```

**注意**: 变量前面需要加上`$`符号。

查看所有已设置的环境变量可以用`env` 或者 `printenv` 命令查看。

```bash
env | less
```

#### 定义变量

```bash
VARIABLE_NAME=value
```

这样设置的变量只在当前 shell 中有效，如果想要在其他 shell 中也生效，可以使用`export`命令。

```bash
export VARIABLE_NAME=value
```

如果你希望永远生效，可以将变量写入配置文件中，如 `~/.bashrc`。

如果你想取消掉某个环境变量，可以使用`unset`命令。

```bash
unset VARIABLE_NAME
```

#### 特殊变量

Shell 还提供了一些特殊的内置变量，例如:

- `$0`: 当前脚本的名称。
- `$1`、`$2`、`$3` 等: 表示传递给脚本或函数的参数。
- `$#`: 表示传递给脚本或函数的参数的个数。
- `$@`: 表示传递给脚本或函数的所有参数的列表。
- `$?`: 表示上一个命令的退出状态。

#### 设置 path

当您键入命令时，您的 PATH 变量定义 shell 将在哪些目录中查找您键入的命令。 它是一个以冒号分隔的目录列表，在 SPECTRE 上可能会很长，反映了您可能已加载的应用程序和程序模块的数量。

```bash
echo $PATH
```

将会显示你的 PATH 变量的内容。

你可以继续在已经存在的 path 变量后添加新的:

> 可以在一行上添加多个，只需要用“:”进行分隔开。

```bash
export PATH=$PATH:~/units174/bin
```

**which**

which 命令可以显示命令的完整路径（前提是该文件位于该路径中）。

```bash
which command
```

如果有多个同名的应用，可以加上参数`-a`来显示全部。

（正常情况下，同名的只会显示第一个）

### Shell 的常用快捷键

- **Tab** = 自动补全命令或者文件/目录名称

- **Ctrl + C** = 终止当前命令

- **Ctrl + A** = 光标移动到<u>行首</u>

- **Ctrl + E** = 光标移动到<u>行尾</u>

- **Ctrl + ← (Left)** = 光标向<u>前移动</u>一个单词

  _MacOS 下测试不可用，可使用下面的 B/F 快捷键_

- **Ctrl + → (Right)** = 光标向<u>后移动</u>一个单词

  _MacOS 下测试不可用，可使用下面的 B/F 快捷键_

- **Ctrl + B** = 光标向后移动（左移）

  _MacOS 下使用 `Esc` 键代替 `Ctrl` 键_

- **Ctrl + F** = 光标向前移动（右移）

  _MacOS 下使用 `Esc` 键代替 `Ctrl` 键_

- **Ctrl + W** = 删除<u>光标前的一个单词</u>

- **Alt + D** = 删除光标后的一个单词

  _MacOS 下使用 `Esc` 键代替 `Alt` 键_

- **Ctrl + U** = 删除光标前的内容

- **Ctrl + K** = 删除光标后的内容

- **Ctrl + Y** = 粘贴删除的内容

- **Ctrl + D** = 退出当前 shell（比如 sort 进入读键盘操作后）

- **Ctrl + L** = <u>清屏</u>

- **Ctrl + R** = 搜索历史命令

### 权限相关的数字及字母

修改文件权限的命令是 `chmod`，修改文件所有者的命令是 `chown`。

在表示权限时，可以使用数字或者字母。

#### 数字权限

在 Linux 中，文件和目录的权限可以用数字表示，如 `755`、`644` 等。

三个位置的数字分别代表了文件所有者、所属组和其他用户的权限。

数字权限的表示意思如下:

- `7`: 读、写、执行权限

- `6`: 读、写权限

- `5`: 读、执行权限

- `4`: 只读权限

- `3`: 读、执行权限

- `2`: 写、执行权限

- `1`: 执行权限

- `0`: 无权限

如: `chmod 755 filename`，表示文件所有者有读、写、执行权限，所属组和其他用户有读、执行权限。

#### 字母权限

在 Linux 中，文件和目录的权限也可以用字母表示，如 `rwxr-xr-x`、`rw-r--r--` 等。

**字母权限的表示意思如下**

- `r`: 读权限

- `w`: 写权限

- `x`: 执行权限(对文件来说表示可以执行，<u>对目录来说表示可以进入</u>)

- `-`: 无权限

如: `chmod u=rwx, g=rx, o=rx filename`，表示文件所有者有读、写、执行权限，所属组和其他用户有读、执行权限。

如果不指定用户，表示所有用户，如: `chmod +x filename`，表示所有用户有执行权限。

**所有符号的含义如下**

- `+`: 添加权限

- `-`: 删除权限

- `=`: 设置权限

- `,`: 分隔符

**所有用户的缩写如下**

- `u`: 所有者

- `g`: 所属组

- `o`: 其他用户

- `a`: <u>所有用户</u>

### /etc/passwd 文件中的字段

`/etc/passwd` 文件中的每一行代表一个用户，每行由 7 个字段组成，字段之间用冒号 `:` 分隔。

类似于下面的格式:

```bash
root:x:0:0:root:/root:/bin/bash
```

**每个字段的含义如下**

1. 用户名: 用户的登录名。

2. 密码: 通常是 `x`，表示密码存储在 `/etc/shadow` 文件中。

3. 用户 ID: 用户的数字 ID。

4. 组 ID: 用户所属组的数字 ID。

5. 注释: 用户的注释信息，通常是用户的全名。

6. 主目录: 用户的主目录路径。

7. shell: 用户登录后使用的 shell。

### /etc/sudoers 文件的字段

`/etc/sudoers` 文件中的每一行代表一个用户或者用户组的权限设置，每行由多个字段组成，字段之间用空格分隔。

类似于下面的格式:

```bash
root ALL=(ALL:ALL) ALL
```

> [!WARNING]
>
> 修改 `/etc/sudoers` 文件需要使用 `visudo` 命令来编辑，以避免语法错误导致系统无法正常使用。

**每个字段的含义如下**

1. 用户名: 用户名或者用户组名。

   如果是用户组名，需要在前面加上 `%` 符号。

2. 主机名: 允许登录的主机名。

   如果是所有主机，可以使用 `ALL`。

3. =: 表示后面的字段是允许执行的命令。

4. (ALL:ALL): 表示允许执行命令的用户和用户组。

5. ALL: 表示允许执行的命令。

   如果不需要用户输入密码，可以在命令前面加上 `NOPASSWD:`。

**常用案例**

```bash
# 允许用户 www-data 在所有主机上以任何用户身份执行 nginx -t 和 nginx -s reload 命令，并且不需要输入密码
www-data ALL=(ALL) NOPASSWD: /usr/sbin/nginx -t, /usr/sbin/nginx -s reload
```

### service 和 systemctl 的区别

`systemctl` 和 `service` 命令都用于管理系统服务，包括启动、停止、重启和检查服务状态等。它们的不同之处在于它们是不同的服务管理工具，适用于不同的系统。

- `systemctl` 是 systemd 的主要命令，用于管理系统的服务和其他系统资源。

- `systemctl` 可以启动、停止、重启和重新加载系统服务，并提供了更多高级功能，如启用/禁用服务、查看服务状态和日志等。

- `service` 命令是一个简单的系统服务管理工具，用于启动、停止和重启系统服务。
- `service` 命令主要用于 SysVinit 系统，这是旧版本的 Linux 系统使用的 init 系统。

虽然在一些新的 Linux 发行版中，`systemctl` 取代了 `service` 命令成为了管理系统服务的首选工具，但在一些较旧的系统中，`service` 命令仍然可以使用，因为系统可能仍然使用着 SysVinit 系统。

### 芯片或 CPU 的架构信息

一般通过 `uname -m` 命令可以查看 CPU 的架构信息。

- `x86_64`: 64 位的 Intel 或 AMD x86 处理器。

- `i386`、`i486`、`i586`、`i686`: 32 位的 Intel x86 处理器。

- `armv7l`、`armv8l`: ARM 处理器，数字和字母表示具体的版本和类型。

- `aarch64`: ARM 64 位处理器。

- `ppc64le`: IBM PowerPC 处理器。

假设你运行了 uname -a 命令，得到了以下输出:

```bash
Linux example.com 5.4.0-65-generic #73-Ubuntu SMP Mon Jan 18 17:25:17 UTC 2021 x86_64 x86_64 x86_64 GNU/Linux
```

- `5.4.0-65-generic` 表示内核版本。

- `#73-Ubuntu SMP Mon Jan 18 17:25:17 UTC 2021` 表示内核编译信息。

- 第一个 `x86_64` 表示硬件平台。

- 第二个 `x86_64` 表示操作系统。

- 第三个 `x86_64` 表示内核。

- `GNU/Linux` 表示具体的操作系统分支。

### 编译安装的常用操作及知识

**一般步骤**

```bash
# 1. 下载源代码
wget http://example.com/package.tar.gz

# 2. 解压源代码
tar -xzvf package.tar.gz

# 3. 进入源代码目录
cd package

# 4. 配置
# 如果需要指定安装目录，可以使用`--prefix`参数
./configure --prefix=/usr/local

# 5. 编译
make

# 6. 安装
make install
```

**编译安装后，撤销安装**

可以通过 `make uninstall` 来卸载已经安装的软件，但是并不是所有的软件都支持这个命令。

## 文本处理

### 修改默认编辑器为 Vim

> Vim 使用教程: [--> 站内链接](./vim)

在某些系统（如 Debian/Ubuntu）提供了 `update-alternatives` 命令用于更改默认软件，如更改默认编辑器、浏览器等。

以下是常用的命令:

- `update-alternatives --config editor`: 更改默认编辑器

  系统会显示所有可用的编辑器，你可以选择一个作为默认编辑器

- `update-alternatives --display editor`: 显示当前默认编辑器

  其中 `link currently points to` 后面的就是当前默认编辑器

### 清空文件文本内容

如果目标只是清空文件，可以用：

```bash
sudo truncate -s 0 example.file
```

也可以用 `echo` 或者 `tee`，使用 `echo` 要注意权限传递的问题，否则即使使用的是 `sudo` 可能也会遇到权限问题：

```bash
# 用 > /dev/null 是为了隐藏 tee 的输出
echo '' | sudo tee example.file > /dev/null
# 用 echo 需要包裹着整个命令
sudo sh -c "echo '' > example.file"
```

### 使用 cat 处理文本文件内容

- `cat file1 file2 > target_file`: 将多个文件**合并**到目标文件中

- `cat file1 file2 >> target_file`: 将几个文件**追加**到目标文件中

- `cat file1 file2 | sort | uniq > target_file`: 将多个文件**合并**并排序去重后写入目标文件

### 使用 sed 操作文本内容（替换、删除、插入等）

`sed` 是一个流编辑器，用于处理文本数据。`sed` 可以用于替换文本、删除文本、插入文本等。

特别是在通过脚本来修改配置文件时，`sed` 是一个非常有用的工具。

#### 基本语法

- `sed [options] 's/old/new/g' filename`: 全局替换文本
  - `s`: 表示替换操作。

  - `g`: 表示全局替换。

  - 不加 `g`，则只替换第一处匹配的文本，如 `sed 's/old/new/' filename` 只替换第一处匹配的文本。

- `sed [options] '/old/d' filename`: 删除匹配的文本行
  - `d`: 表示删除匹配的文本行。

- `sed [options] '/old/i\new_text' filename`: 在匹配的文本行之前插入新文本
  - `i`: 在匹配的文本行之前插入新文本。

  如: `sed '/pattern/i\new_text' filename` 在匹配到 `pattern` 的行之前插入 `new_text`。
  - `sed [options] '/old/a\new_text' filename`: 在匹配的文本行之后添加新文本

#### options 选项

- `-i`: 直接修改文件内容。

  `-i.bak`: 修改文件内容，并备份原文件。

- `-e`: 多次替换。

#### 实用案例

```bash
# 批量替换文件中的文本（先预览不直接修改）
find /path/to/files -type f -name "*.conf" -exec grep -Hn "https://old.example.com/" {} +

# 批量替换文件中的文本（并备份原文件）
find /path/to/files -type f -name "*.conf" -exec sed -i.bak 's#https://old.example.com/#https://new.example.com/#g' {} +

# 一键还原 .bak 备份文件
find /path/to/files -type f -name "*.bak" -exec sh -c 'mv -f "$1" "${1%.bak}"' _ {} \;
```

- `_ {}`: 惯用写法，表示将文件名作为参数传递给命令，`_` 是一个占位符（可以是任意名称），`{}` 是 `find` 当前匹配的文件路径

- `-exec ... {} +`: 表示将多个文件作为参数一次性传给命令

- `-exec ... {} \`: 表示对每个文件执行命令，每找到一次就执行一次

- `'mv -f "$1" "${1%.bak}"'`: 中的 `${变量%模式}` 是 shell 的字符串操作，表示从 **变量的结尾** 开始，删除 **匹配模式** 的最短部分。

  `%%` 表示删除最长的匹配模式，在本案例中，`.bak` 只有一个，则没有区别

### 使用 awk 处理文本数据

`awk` 是一个强大的文本处理工具，可以用于格式化文本、提取数据、计算数据等。

每列的数据称为一个字段，`awk` 默认以空格作为字段分隔符，可以使用`-F`参数指定其他分隔符。

#### 最佳实践

- 为了减少 `awk` 需要处理的数据量，可以先使用 `grep` 命令来过滤数据。

- 如果确保某列被当作数字处理，可以使用 `+0` 来强制转换为数字。

  如: `awk '{print $1 + 0}' filename`

#### 基本语法

```bash
awk [options] 'pattern { action }' filename
```

- `pattern`: 可选，用于指定要匹配的模式。

- `action`: 动作，用于处理匹配的文本行。

#### 模式

`pattern` 是一个模式，用于匹配文本行。`pattern` 可以是一个正则表达式、一个条件表达式、一个范围表达式等。

```bash
awk '/pattern/ { action }' filename
```

- `/pattern/`: 正则表达式，用于匹配文本行。

- `!`: 逻辑非，用于取反。

- `&&`: 逻辑与，用于组合多个条件。

- `||`: 逻辑或，用于组合多个条件。

- `BEGIN`: 在处理文本行之前执行。

- `END`: 在处理完所有文本行后执行。

#### 操作块

`{ action }` 是一个操作块，用于处理匹配的文本行。操作块可以包含多个命令，多个命令之间使用分号分隔。

```bash
awk '{ print $1, $2 }' filename
```

可以使用分号将多个操作块连接在一起。

```bash
awk '{ print $1; print $2 }' filename
```

逻辑块中也可以进行逻辑判断。

```bash
awk '{ if ($1 > 10) print $1 }' filename
```

#### 内置函数

`awk` 提供了一些内置函数，用于处理文本数据。

- `length(string)`: 返回字符串的长度。

- `print`: 打印文本行。

- `printf`: 格式化打印文本行。

  格式化字符串中的占位符:
  - `%s`: 字符串

  - `%d`: 整数

  - `%f`: 浮点数

- `tolower(string)`: 将字符串转换为小写。

#### 内置变量

`awk` 提供了一些内置变量，用于处理文本数据。

- `$0`: 整个文本行。

- `$1`、`$2`、`$3`: 第一个、第二个、第三个字段。

- `NF`: 字段数量。

- `NR`: 行号。

- `FS`: 字段分隔符，默认为空格。

- `OFS`: 输出字段分隔符，默认为空格。

**示例**

- 打印文件的第一列

  ```bash
  awk '{ print $1 }' filename
  ```

- 处理 nginx 的日志文件

  具体代码可以在 `网络` --> `获取服务器流量消耗信息` 中查看。

### less 查看文件支持更多操作

1. **搜索**:
   - `/关键词` 正向搜索（向下搜索）
   - `?关键词` 反向搜索（向上搜索）
   - `n` 继续查找下一个匹配项（同方向）
   - `N` 查找上一个匹配项（反方向）
2. **跳转**:
   - 使用 `g` 命令跳转到文件的开头。
   - 使用 `G` 命令跳转到文件的末尾。
   - 使用 `1G` 命令跳转到文件的第一行。
   - 使用 `n<Enter>` 命令跳转到文件的第 n 行。
3. **标记位置**:
   - 按下 `m` 键后输入一个字母（比如 `a`）以在当前位置标记。然后，可以使用 `'a` 命令回到该标记位置。
4. **显示行号**:
   - 按下 `-N`（大写 N）命令可以显示行号。
5. **执行外部命令**:
   - 按下 `!` 键后输入要执行的外部命令，然后按 Enter 键。例如，`!ls` 可以执行 `ls` 命令并显示结果。
6. **切换布局**:
   - 按下 `v` 键可以切换到编辑器模式，以便在 `vi` 或其他编辑器中编辑当前文件。
7. **退出**:
   - 按下 `q` 键退出 `less`。

### tail/les/watch 实时查看监控文件变化

`tail -f` 命令可以实时查看文件的变化

```bash
tail -n 10 -f filename
```

`less +F` 命令也可以实时查看文件的变化

```bash
less +F filename
```

- `+F`: 进入文件尾部并开始跟踪。

- `Ctrl + C`: 退出跟踪模式。

- `Shift + F`: 进入跟踪模式。

`watch` 命令可以<u>定期执行一个命令，并显示结果</u>

```bash
watch -n 1 'ls -l'
```

- `-n 1`: 每秒执行一次命令。

- `watch -n 1 'tail -n 10 filename'`: 每秒查看文件的最后 10 行。

### 使用 grep 查找文本

`grep` 可以查找文件中的文本，也可以查找命令的输出。

下面是一些常用的 `grep` 命令示例:

```bash
# 查找文件中包含 "example.com" 的行
grep "example.com" filename
# 递归查找目录下包含 "example.com" 的文件
grep -r "example.com" /path/to/directory
# 递归查找目录下包含 "example.com" 的文件，并显示文件名和行内容，启用扩展正则表达式
grep -Er "example.com" /path/to/directory
# 递归查找目录下包含 "example.com" 的文件，并显示文件名和行内容，忽略大小写
grep -ri "example.com" /path/to/directory
# 递归查找目录下包含 "example.com" 的文件，并显示文件名和行内容，并显示行号
grep -rn "example.com" filename
# 递归查找目录下包含 "example.com" 的文件，并只显示文件名（默认显示文件名和行内容）
grep -rl "example.com" /path/to/directory
# 以文本方式查看二进制文件
grep -a "text" filename
# 查找以 "sc" 开头的数字
grep -a "sc[0-9]*" filename
# 递归查找目录下包含 "example.com" 的文件，排除 node_modules 目录和 .log 文件
grep -Er "example.com" /path/to/directory --exclude-dir=node_modules --exclude='*.log'

```

还可以结合 `find` 命令限定文件格式，例如:

```bash
# 查找 Nginx 配置文件中包含 "example.com" 的文件
find /etc/nginx/vhost -type f -name "*.conf" -exec grep -H "example.com" {} +
```

### 使用 grep 比较文件内容

如果想要比较两个文件的内容，也可以使用 `grep` 命令。

**相关参数**

- `v`: 反转匹配（仅显示 不匹配 模式的行）

- `x`: 只匹配整行（整行必须匹配模式，而不是部分匹配）

- `F`: 按照固定字符串进行匹配（而非正则表达式）

  可以避免特殊字符被解释为正则表达式的元字符，提高匹配速度

- `f`: 从 `FILE` 中读取模式（每行一个模式）

- `i`: 忽略大小写

**常用示例**

```bash
# 比较两个文件的内容，只显示两个文件中相同的行
grep -xFf file1 file2
# 比较两个文件的内容，只显示 file2 中不在 file1 中的行(可以用于查找新增的行或者删除的行)
grep -vxFf file1 file2
# 将 file1 中不在 file2 中的行追加到 diff.txt 文件中
grep -vxFf file2 file1 >> diff.txt
```

## 文件和目录

我们可以结合多个命令来完成一些复杂的操作，比如查找大文件、合并文件、创建多个文件等。

### 打印文件及目录的树形结构

我们可以利用 `find` 来实现一个简单的文件树形结构。

```bash
find . | sed -e 's|[^/]*/|│   |g' -e 's|│   \([^│]\)|├── \1|'
```

- `sed` 命令用于对文本进行替换操作。

  `s|[^/]*/|│   |g` 表示将每个目录层级替换为 `│   `，以形成树形结构。
  `s|│   \([^│]\)|├── \1|` 表示将最后一级目录替换为 `├── `，以突出显示文件或目录的名称。

每次输入很麻烦，想快速查看目录结构，可以通过建立一个别名来实现。

```bash
alias tree="find . | sed -e 's|[^/]*/|│   |g' -e 's|│   \([^│]\)|├── \1|'"
```

如果你希望这个别名长期生效，可以将其添加到 `~/.bashrc` 文件中。

### 查找大文件并排序

**方法一、使用 du 命令**

`du`命令用于查看文件和目录的磁盘使用情况。

假设我们想查找指定目录下最大的 10 个文件和目录，可以使用以下命令:

```bash
du -ah /path/to/directory | sort -rh | head -n 10
```

- `du -ah /path/to/directory` 用于查看指定目录下所有文件和目录的大小

- `sort -rh` 用于按照文件大小逆序排序

- `head -n 10` 用于显示前 10 行。

**方法二、使用 find 命令**

`find`命令用于查找文件和目录。

假设我们想查找指定目录下大于 100MB 的文件，可以使用以下命令:

```bash
find /path/to/directory -type f -size +100M -print0 | xargs -0 ls -lh | awk '{ print $9 ": " $5 }'
```

- `find /path/to/directory -type f -size +100M -print0` 用于查找大于 100MB 的文件

- `xargs -0 ls -lh` 用于显示文件的详细信息

- `awk '{ print $9 ": " $5 }'` 用于显示文件名和大小。

如果要求不高，我们可以使用以下命令:

```bash
find /path/to/directory -type f -size +100M -print0 | xargs -0 du -h | sort -nr
```

- `xargs -0 du -h` 用于显示文件的大小

- `sort -nr` 用于按照文件大小逆序排序。

**方法三、使用 ncdu 命令**

`ncdu` 是一个交互式的磁盘使用情况分析工具，通常需要额外安装。

具体内容可以看: [ncdu文档](/notes/mac.html#ncdu-磁盘使用分析工具)

### 找出小文件过多的目录

有时候即使磁盘空间足够，但小文件过多也会导致性能下降，甚至会因为消耗完 inode 而导致无法创建新文件。

可以使用下列命令来快速找出小文件过多的目录：

```bash
sudo find / -xdev -type f | cut -d/ -f2 | sort | uniq -c | sort -nr | head -20
```

如果 inode 已经耗尽，上面命令可能因为无法在 `/tmp` 目录创建临时文件而失败。

这个时候你可以用下列命令来找出小文件过多的目录（无需创建中间文件）：

```bash
du --inodes -d 3 / 2>/dev/null | sort -nr | head -20
```

这个命令基于 inode 数量排序，而非文件大小，`sort` 只在内存排序。

如果你想统计所有小于指定大小的文件数量（例如 < 4KB），可以结合 `find` 和 `awk` 命令来实现（仅显示根目录）：

```bash
find / -xdev -type f -size -4k 2>/dev/null | awk -F/ '{print "/"$2}' | uniq -c
```

然后你可以进一步检查某路径下小文件的数量，可以用 `ls -lUR` + `awk`，例如只看 `/var/lib` 目录：

```bash
ls -lUR /var/lib 2>/dev/null | awk '$5 < 4096 {count++} END {print count}'
```

### 快速比较两个文件

- 需要记录校验值、验证下载文件或跨设备传输时，推荐使用 SHA-256。
- MD5 可用于一般文件比对，但不适合安全敏感的完整性验证。

#### 查看文件 MD5 和 SHA-256

Linux（Ubuntu）：

```bash
# ============================================
# 查看文件 MD5 值
    # Linux（Ubuntu）
md5sum file.zip
    # macOS（Darwin）
md5 file.zip
    # windows（cmd）
certutil -hashfile file.zip MD5

# ============================================
# 查看文件 SHA-256
    # Linux（Ubuntu）
sha256sum file.zip
    # macOS（Darwin）
shasum -a 256 file.zip
    # windows（cmd）
certutil -hashfile file.zip SHA256

# ============================================
# 比较两个文件的 Hash
    # Linux（Ubuntu）
md5sum file1.zip file2.zip
    # macOS（Darwin）
md5 file1.zip file2.zip
    # windows（cmd）
certutil -hashfile file1.zip MD5
certutil -hashfile file2.zip MD5
```

#### 比较两个文件内容是否相同

```bash
# Linux / macOS 通用
cmp -s file1.zip file2.zip && echo "文件内容相同" || echo "文件内容不同或比较失败"
```

#### 额外比较方法

查看文件大小：

```bash
# Linux
stat -c '%s' file.zip

# macOS
stat -f '%z' file.zip
```

### 快速统计目录内文件个数

可以先列出目录下的所有文件和子目录，并且通过`grep`命令筛选出文件行（以`-`开头），最后使用`wc -l`命令统计行数。

```bash
ls -l | grep "^-" | wc -l
```

### 快速创建多个文件或者目录

可以使用`{1,2,3}`这种方式来创建多个文件或者目录F

```bash
mkdir newDir{1,2,3}
```

如果想创建多个层级的目录，可以使用`-p`参数

```bash
mkdir -p newDir/{subDir1,subDir2}
```

### 保留日志最后 N 行

有时日志文件会变得非常大，可以使用`tail`命令保留日志文件的最后 N 行，来实现减小日志文件大小的目的。

```bash
tail -n 1000 logfile > logfile.new
mv logfile.new logfile
```

_有时候空间并不会立刻释放出来，可以考虑重启服务或者服务器来立即释放空间。_

### find 查找文件并操作

#### 基础实用案例

```bash

# 查找文件，指定深度为 1，只查找当前目录下的文件，并且按名称排序
find . -name "*.service" -maxdepth 1 -type f | sort

# 查找文件并按照文件大小排序
find . -type f -exec ls -l {} + | sort -k 5n
# 或者
find . -type f -printf "%s %p\n" | sort -n

# 查找文件并随机选择一个
find . -type f | shuf -n 1

# 批量修改文件名
find ./ -type f -name "*.7z" -exec sh -c 'f="$1"; mv -f "$f" "${f%.7z}.7z1"' _ {} \;

# 查找某段时间内修改过的文件
  # 修改时间晚于 2026-05-01 00:00:00 且早于 2026-05-31 23:59:59 的文件
find . -type f -newermt "2026-05-01 00:00:00" ! -newermt "2026-05-31 23:59:59"

# 定时任务自动删除昨天的日志文件
0 2 * * * find /path/to/logs -type f ! -newermt "$(date +\%Y-\%m-\%d\ 00:00:00)" -delete > /dev/null 2>&1
  # 定时任务自动删除3天前的日志文件
0 2 * * * find /path/to/logs -type f ! -newermt "$(date -d '3 days ago' +\%Y-\%m-\%d\ 00:00:00)" -delete > /dev/null 2>&1
```

#### 修改文件及目录时间

文件的自带时间戳主要有三种，除了改变时间（ctime）不能被直接手动修改（它是系统自动记录的）以外，访问时间（atime）和修改时间（mtime）都可以任意修改。

```bash
# ============================================
# 修改访问时间和修改时间（不包括创建时间）
# ============================================
# 修改目录下所有文件及目录的访问时间和修改时间为当前时间
find /path/to/directory -exec touch {} +

# 快速将当前目录及所有子目录下的文件时间全部修改
find . -exec touch -d "2026-05-01 12:00:00" {} +
# Or
find . -exec touch -d "2 days ago" {} +
# Or
find . -exec touch -d "next正午" {} +

# 让当前目录下的所有文件的时间戳，完美复制 index.php 的时间
find . -exec touch --reference=index.php {} +

# ============================================
# 修改包括创建时间在内的所有时间戳（通过修改系统时间来实现）
#     注意：修改系统时间可能会对系统和应用程序产生影响，请谨慎操作
# ============================================
# 断开网络时间同步（防止系统自动把时间校准回来）
sudo timedatectl set-ntp false
# 将系统时间修改为你想要的“过去的时间”
sudo date -s "2026-05-01 12:00:00"
# 去对文件进行操作
find . -exec touch {} +
# 恢复正常的系统时间
sudo timedatectl set-ntp true
```

### 解压缩文件(tar,zip,7z)

`tar` 命令用于创建和解压缩 tarball 文件，`zip` 命令用于创建和解压缩 zip 文件。

#### 压缩包查看命令

- `zcat`: 查看压缩文件内容（可以不解压直接查看，支持 gzip 压缩）

- `gunzip -c`: 查看压缩文件内容（可以不解压直接查看，支持 gzip 压缩）

#### 解压缩命令 tar

**常用参数**

- `c`: 创建压缩文件

- `x`: 解压缩文件

- `z`: <u>使用 gzip 压缩</u>

- `j`: <u>使用 bzip2 压缩</u>

- `J`: <u>使用 xz 压缩</u>

- `v` 显示详细信息

- `f` 指定归档文件名

- `C` 指定解压缩目录（解压到指定目录）

- `r` 向归档文件中添加文件

- `t` 显示归档文件中的内容（通常使用 `-tf` 来查看）

**常见后缀及对应的压缩格式**

- `.tar.gz` 或 `.tgz`: 使用 gzip 压缩

  `gz` 后缀只是“压缩容器”，如果没有 `.tar`，无法表示这是一个归档文件（恢复文件的集合）。

- `.tar.bz2` 或 `.tbz2`: 使用 bzip2 压缩

- `.tar.xz` 或 `.txz`: 使用 xz 压缩

- `.zip`: 使用 zip 压缩

**创建压缩文件**

> 下面的命令会创建一个以当前日期和时间命名的压缩文件，包含指定的文件或目录。

```bash
# 压缩多个文件
tar -czvf archive_$(date +'%Y%m%d_%H%M%S').tar.gz file1 file2 file3
# 压缩目录
tar -czvf archive_$(date +'%Y%m%d_%H%M%S').tar.gz /path/to/directory
# 压缩目录并排除某些文件（多个文件添加多个 --exclude 参数）
tar -czvf archive_$(date +'%Y%m%d_%H%M%S').tar.gz --exclude='*.log' --exclude='runtime/temp/*' --exclude='.git' /path/to/directory
# 压缩目录并排除某些文件（使用 --exclude-from 参数从文件中读取要排除的文件列表）
tar -czvf archive_$(date +'%Y%m%d_%H%M%S').tar.gz --exclude-from=exclude.txt /path/to/directory
```

- `--exclude` 参数需要在目标目录之前使用。

**解压缩文件**

```bash
tar -xzvf archive.tar.gz -C /path/to/extract
```

- `-C` 参数指定解压缩目录，不指定则默认解压缩到当前目录。

**查看压缩包内容**

```bash
tar -tvf archive.tar.gz
```

要注意参数`-z`表示使用 gzip 压缩，如果是其它格式的压缩文件，可以使用`-j`（bzip2）或者`-J`（xz）。

**查看特定文件的内容（不解压）**

如果要直接查看归档中的某个文件，可以使用 `tar` 和 `less`：

```bash
tar -xzOf archive.tar.gz path/to/file | less
```

#### 解压缩命令 zip / unzip

**常用参数**

- **zip**: 压缩文件

  `-v` 显示详细信息

  `-r` 递归处理指定目录及子目录

  `-u` 更换较新的文件到压缩文件内

  `-d` 删除 zip 文件中的文件

  `-m` 移动文件到 zip 文件中

  `-q` 静默模式

  `-o` 覆盖已有文件

  `-l` 显示文件列表

  `-T` 测试 zip 文件

  `-x` 排除文件

  `-j` 只压缩该目录下的所有文件，不带目录名

- **unzip**: 解开压缩文件

  先确保有安装 `unzip` 工具：`apt install unzip`

  `-d` 指定解压缩目录，目录不存在会创建

  `-l` 显示压缩文件内容

  `-t` 测试压缩文件

  `-v` 显示详细信息

  有些 zip 包如果是 Windows 创建的，Linux 下可能解压中文会乱码，可以加参数 `unzip -O CP936 yourfile.zip`（特别是中文 Windows）

**创建 zip 文件**

```bash
zip -r archive.zip /path/to/directory
```

- `-r` 递归压缩

如果是单文件，可以不用加`-r`参数。如: `zip archive.zip file1 file2 file3`

**解压缩 zip 文件**

解压缩可以用`unzip`命令

```bash
unzip archive.zip -d /path/to/extract
```

解压缩前可以使用`unzip -l archive.zip`命令查看压缩包内容，以确定目录等情况，避免解压缩后混乱。

#### 解压缩命令 7z

MacOS 上可以使用 `brew install p7zip` 安装 7z 工具。

**基本语法**

```bash
7z <命令> [选项参数] <压缩包名> <文件或目录>
```

其中：

| 部分           | 含义                                         |
| -------------- | -------------------------------------------- |
| `<命令>`       | 具体操作，比如 `a`（添加/压缩）、`x`（解压） |
| `[选项参数]`   | 控制压缩方式、密码、输出路径等               |
| `<压缩包名>`   | 输出文件，例如 `backup.7z`                   |
| `<文件或目录>` | 要压缩或解压的文件                           |

**常用命令**

- `a` 添加文件到压缩包（压缩）

- `x` 解压文件（保留原路径）

- `e` 解压文件到当前目录（不保留路径）

- `l` 列出压缩包内容

- `t` 测试压缩包完整性

- `d` 删除压缩包内的文件

- `u` 更新压缩包中的文件

**常用参数**

- `-t7z` 指定压缩格式（7z 格式）

  如果不指定会根据压缩包名称自动识别格式

- `-mx=9` 压缩等级（0–9）

  默认为 5，如果设置为 0，则不压缩，只归档。

- `-mmt=on` 启用多线程

- `-m0=lzma2` 使用 LZMA2 算法（默认）

- `-v2g` 分卷压缩，每卷 2 GB

- `-pPASSWORD` 设置密码

- `-mhe=on` 启用头部加密（隐藏文件名）

**输出参数及其它**

- `-oDIR` 解压到指定目录

- `-y` 自动回答“是”

- `-sdel` 压缩后删除原文件

- `-ssw` 包含被其他进程占用的文件

- `-r` 递归包含子目录

- `-aoa` 覆盖所有现有文件

- `-aos` 跳过已存在的文件

- `-bb` 显示详细日志

**常用指令组合**

```bash
# 文件夹压缩
7z a -t7z -mx=5 backup.7z ./Documents

# 带密码+加密文件名（需要输入密码）
7z a -t7z -mx=7 -p -mhe=on secure.7z ./data
# 带密码（密码为 shejibiji.com）
7z a -t7z -mx=7 -p'shejibiji.com' -mhe=on secure.7z ./data

# 分卷压缩（每卷 2GB）
7z a -t7z -v2g bigdata.7z ./Videos

# 解压文件
7z x secure.7z -o./output -y

# 测试压缩包完整性
7z t archive.7z

# 列出压缩包内容
7z l archive.7z
```

### 远程复制文件（scp）

`scp` 命令是一个用于在 Linux 系统之间复制文件和目录的命令行工具。它使用 SSH 协议来加密传输数据，因此非常安全。

`scp` 命令通常用于将文件从本地系统复制到远程系统，也可以用于在远程系统之间复制文件。

```bash
# 复制远程文件到本地
scp username@remote_host:/path/to/remote/file /path/to/local/destination
# 本地文件复制到远程服务器（指定远程服务器端口）
scp -P 22 /path/to/local/file username@remote_host:/path/to/remote/destination
# 支持同时复制多个文件（支持通配符）
scp /path/to/local/file1 /path/to/local/file2 username@remote_host:/path/to/remote/destination
scp *.tar.gz username@remote_host:/path/to/remote/destination
```

还可以添加参数:

- `-r` 递归复制，复制目录时需要带上

- `-P` 指定端口

- `-p` 保留文件属性

- `-q` 静默模式

- `-C` 压缩传输数据

### 远程同步文件（rsync）

`rsync`比`scp`更加强大，它可以在本地和远程系统之间同步文件和目录，支持增量传输（只传输更改的部分），可以快速复制大文件。

```bash
# 本地文件复制到远程服务器
rsync -avz -e "ssh -p 22" /path/to/local/file username@remote_host:/path/to/remote/destination
# 远程文件复制到本地
rsync -avz username@remote_host:/path/to/remote/file /path/to/local/destination
```

- `avz` 分别代表着 `archive`、`verbose` 和 `compress` 选项，它们分别用于保留文件属性、显示详细信息和压缩传输数据。

  简单使用的话，可以只使用`-av`参数。

- `-e`参数，它允许你指定一个自定义的 SSH 端口，如果是默认的 22 端口，可以省略。

- 如果想要显示进度条，可以添加 `--progress` 参数。

- rsync 允许**断点续传**，如果传输中断，可以重新运行命令，rsync 会从中断的地方继续传输。

  加上 `--partial`参数可以只传输文件的一部分，而不是整个文件，这对于大文件的传输非常有用。

- `--delete` 参数可以删除目标目录中不存在的文件，这对于**目录镜像**非常有用。

  如: `rsync -av --delete username@remote_host:/path/to/remote/ /path/to/local/`

- `--exclude` 参数可以排除某些文件或目录，如: `--exclude='*.log'`

  如果有多个需要排除的目录，可以使用 `--exclude-from` 参数，后面跟一个文件名，文件中每行一个排除项。

## 用户和权限

- 用户的配置文件一般在`/etc/passwd`

- 用户组的配置文件一般在`/etc/group`

- 用户的密码文件一般在`/etc/shadow`

### 创建新用户并添加到 sudo 组

```bash
# 创建一个新用户
useradd -m -s /bin/bash username
# 设置用户密码
passwd username
# 添加到 sudo 组（CentOS/RHEL 系统中是 wheel 组，如果是 Debian/Ubuntu 系统中是 sudo 组）
usermod -aG wheel username
```

### 修改用户权限

#### 允许用户使用 sudo 命令

允许用户使用 `sudo` 命令，可以将用户添加到 `sudo` 组中（Debian/Ubuntu 系统）。

不同的 linux 系统中，`sudo` 组可能不同，可以通过 `/etc/sudoers` 文件查看。

> [!WARNING]
>
> 修改 `/etc/sudoers` 文件需要使用 `visudo` 命令来编辑，以避免语法错误导致系统无法正常使用。

或者修改 `/etc/sudoers` 文件，添加如下内容，也可以实现相同的效果。

```bash
username ALL=(ALL) ALL
```

#### 配置无密码 sudo 权限

如果想要允许用户在执行`sudo`命令时不需要输入密码，可以在 `/etc/sudoers` 文件中添加如下内容：

```bash
username ALL=(ALL) NOPASSWD: ALL
```

#### 确认用户的 sudo 权限

```bash
sudo -l -U username
```

- `-l` 参数用于列出用户的 sudo 权限。

- `-U` 参数用于指定用户。

## 系统信息管理

### 查看及修改主机信息

> 主机的名称是服务器的标识，可以通过主机名来访问服务器，配置文件在 /etc/hostname

- `hostname`: 查看主机名

  `hostname newname` 修改主机名（临时）

  `hostnamectl set-hostname newname` 修改主机名

  `hostnamectl set-hostname newname --static` 修改静态主机名

  `hostnamectl set-hostname newname --pretty` 修改主机名的美观名称

  `hostnamectl set-hostname newname --transient` 修改临时主机名

如果要查看系统信息，也可以安装一个`neofetch`工具，它可以显示系统信息。

### 查看系统的芯片和其他硬件信息

- `lscpu`: 查看 CPU 信息

  显示有关 CPU 架构的信息，包括其类型、核心数、架构等。

- `cat /proc/cpuinfo`: 查看 CPU 信息

  `cat /proc/cpuinfo | grep 'processor' | wc -l` 可以查看 CPU 的核心数

- `free -h`: 查看内存使用情况

- `cat /proc/meminfo`: 查看内存信息

  `cat /proc/meminfo | grep 'MemTotal'` 可以查看总内存大小

- `lsblk`: <u>查看块设备信息(列出所有存储设备也就是磁盘的大小)</u>

  从设备名（磁盘名）可以看出磁盘类型：
  - `nvme0n1` NVMe
  - `sda` SATA SSD
  - `sdb` HDD

- `df -h --total`: 查看磁盘使用情况(关注已挂载分区的使用情况)

- `fdisk -l`: 查看磁盘分区信息

- `lshw`: 查看硬件信息

  显示有关系统硬件的详细信息，包括 CPU、内存、磁盘、网络适配器等。

- `lspci`: 查看 PCI 设备信息

- `sudo dmidecode`: 查看硬件信息(用于从系统的 BIOS 中提取硬件信息。=)

  你可以使用具体的选项来查看特定的硬件信息:

  `sudo dmidecode -t processor` 查看处理器信息

  `sudo dmidecode -t memory` 查看内存信息

  `sudo dmidecode -t bios` 查看 BIOS 信息

## 存储磁盘与内存管理

### 磁盘分区和挂载

磁盘分区和挂载是 Linux 系统中管理存储设备的基本操作。分区是将一个物理磁盘划分为多个逻辑部分，每个部分可以独立使用和管理。挂载是将一个分区或设备连接到文件系统中，使其成为系统的一部分。

```bash
# 查看块设备信息
lsblk
# 列出磁盘ID等信息
blkid
# 查看磁盘分区信息
fdisk -l

# TODO
https://chatgpt.com/c/69fb1012-ea48-8324-b29f-ae270e35f35f
```

### Swap 交换分区

Swap（交换分区/交换文件）是 Linux 的“虚拟内存”，当内存不够用时，把一部分不活跃的数据临时放到磁盘上，避免进程因为内存不足被系统直接杀掉（OOM Kill）。

#### 查看及管理

```bash
# 查看内存
free -h
# 或查看 swap 文件或分区
swapon --show
# 关闭并删除 Swap（假设 swap 是 /swapfile）
sudo swapoff /swapfile
sudo rm /swapfile
```

#### swappiness

Linux 有一个控制 Swap 使用积极性的内核参数叫 `swappiness`，取值范围是 0 到 100，0 表示尽量不使用 Swap，100 表示尽量使用 Swap。

所以你必须先查看当前系统的 swappiness 值，如果是 `0` 的话，即使配置了 swap 文件，也不会被使用。

```bash
# 查看积极性的内核参数 swappiness
cat /proc/sys/vm/swappiness

# 临时生效
# 直接把值写入当前运行的内核内存中，执行后会立即生效
sudo sysctl -w vm.swappiness=30

# 永久生效
# 修改 /etc/sysctl.conf 文件，添加或修改下行
vm.swappiness = 30
# 如果是是先修改了 /etc/sysctl.conf 文件，可以再执行下面的命令让配置立即生效
sudo sysctl -p
```

#### 创建 swap 空间

```bash
# 创建一个 1024MB（1GB）的新 swapfile
sudo dd if=/dev/zero of=/swapfile bs=1M count=1024
# 瞬间分配 1G 空间（代替上面 dd 命令，效率更高，但不兼容某些旧系统）
sudo fallocate -l 1G /swapfile

# 设置权限（必须，否则无法启用）：
sudo chmod 600 /swapfile
# 格式化为 swap
sudo mkswap /swapfile
# 启用 swap
sudo swapon /swapfile

# 确保开机自动挂载（非常重要）
sudo vim /etc/fstab
# 添加这一行（如果原来有 swapfile，要删掉旧的换成新的）
/swapfile swap swap defaults 0 0
```

> [!TIP]调整 swap 大小
> 想要调整 swap 大小，可以先关闭并删除旧的 swap 文件，然后按照上面的步骤创建新的 swap 文件。

## 系统及进程

### 系统监控工具

#### top

`top` 是一个实时的系统监控工具，可以用来查看系统的 CPU、内存、磁盘等资源的使用情况。

`top` 顶部的这一行通常长这样（根据系统略有不同）：

```bash
%Cpu(s):  10.0 us,  5.0 sy,  0.0 ni, 80.0 id,  5.0 wa,  0.0 hi,  0.0 si,  0.0 st
```

- `us`: 用户空间占用（用户程序）

- `sy`: 内核空间占用（系统调用等）

- `id`: 空闲

- `wa`: I/O 等待

- `hi`: 硬件中断

- `si`: 软件中断

- `st`: 被虚拟机抢占的时间

> [!TIP]
> 顶部的 `%Cpu(s)` 显示的是系统所有 CPU 核心的平均使用情况；例如 `us` 表示用户空间的平均 CPU 占用。
> 下方进程列表中的 `%CPU` 表示该进程在整个系统上所有核心的 **总 CPU 占用率**，可以超过 100%。

`top` 进程列表中的列通常包括：

- `PID`: 进程 ID

- `USER`: 进程所有者

- `PR`: 进程优先级

- `NI`: 进程的 nice 值（优先级调整）

- `VIRT`: 进程使用的虚拟内存大小（单位为 KB）

- `RES`: 进程使用的<u>物理内存大小</u>（单位为 KB）

- `SHR`: 进程使用的共享内存大小（单位为 KB）

- `%CPU`: 进程使用的 CPU 占用率

- `%MEM`: 进程使用的物理内存占用率

- `TIME+`: 进程使用的 CPU 时间

- `COMMAND`: 进程的命令行

### 进程状态分析

> `ps` 和 `top` 占用统计口径是不同的，`ps` 显示的是 进程自启动以来的平均占用率，`top` 显示的是 实时瞬时占用率。

#### 查看进程 CPU 占用总和

比如我要查看 **php-fpm 进程总体占用的 CPU 总和**，可以使用以下命令：

```bash
ps -C php-fpm -o %cpu= | awk '{s+=$1} END {printf "php-fpm total CPU usage: %.2f%%\n", s}'
```

**说明**：

- `ps -C php-fpm`: 查找所有名为 `php-fpm` 的进程
- `-o %cpu=`: 仅输出 CPU 占用（去掉列名）
- `awk '{s+=$1} END {printf ...}'`: 累加所有进程的 CPU 占用并输出

#### 查看进程 CPU 和内存占用总和

可以使用以下命令：

```bash
ps -C php-fpm -o %cpu=,%mem= | awk '{cpu+=$1; mem+=$2} END {printf "CPU: %.2f%%, MEM: %.2f%%\n", cpu, mem}'
```

### 使用 PS 查找进程

- `ps aux`: 查看所有进程

  `ps aux | grep nginx` 查找 nginx 进程

  `ps aux | grep php-fpm` <u>查找 php-fpm 进程</u>

  _`lsof -i :port` 可以用来查看占用指定端口进程情况（可能需要安装 `lsof`）_

- `ps -p PID`: 查看指定 PID 的进程

- `ps -C process_name`: 查看指定名称的进程

- `pidof process_name`: 获取指定进程的 PID

### 使用 kill 关闭进程

- `kill -QUIT PID`: 优雅关闭指定 PID 的进程（推荐，允许进程有序关闭）

- `kill -9 PID`: 关闭指定 PID 的进程（强制关闭）

  `-9` 表示强制关闭进程（不进行清理操作），可以跟多个 PID，用空格隔开

  如 `killall -9 php-fpm` <u>关闭所有 php-fpm 进程</u>

## 应用管理

在 Centos 或 RHEL 系统中，可以使用 `yum` 命令来管理软件包。

在 Ubuntu/Debian 系统中，可以使用 `apt` 命令来管理软件包。

### yum 管理工具的使用

#### 常用命令

- `yum repolist all | grep <package_name>`: 查看所有软件列表

  `yum repolist enabled` 查看已启用的软件源列表

- `yum-config-manager --add-repo <repo_url>`: 添加新的软件源

  `yum-config-manager --enable <repo_name>` 启用软件源

  `yum-config-manager --disable <repo_name>` 禁用软件源

- `yum search <package_name>`: 搜索软件包

- `yum info <package_name>`: 查看软件包信息

- `yum install <package_name>`: 安装软件包

- `yum update <package_name>`: 更新软件包

- `yum upgrade`: 升级系统中的已安装软件包

  可能会移除不需要的依赖项，可以使用`yum upgrade --skip-broken`来跳过。

- `yum reinstall <package_name>`: 重新安装软件包

- `yum list`: 列出所有可用的软件包

  `yum list installed` 查看已安装的软件列表

  `yum list updates` 查看可更新的软件列表

- `yum remove <package_name>`: 卸载软件包

- `yum autoremove <package_name>`: 深度卸载软件包

- `yum clean all`: 清除缓存

- `yum makecache`: 重新生成缓存

#### 更新镜像源

可以通过修改`/etc/yum.repos.d`目录下的`.repo`文件来更换镜像源。

```bash
# 备份原文件
cp /etc/yum.repos.d/CentOS-Base.repo /etc/yum.repos.d/CentOS-Base.repo.bak
# 下载新的镜像源
# CentOS 6
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-6.repo
# CentOS 7
wget -O /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo
# 清除缓存
yum clean all
yum makecache
```

更改后可以使用 `yum repolist all` 命令查看是否生效。

### apt 管理工具的使用

`apt` 是一个用于管理软件包的高级工具，它提供了一组用于搜索、安装、更新和删除软件包的命令。

#### 常用命令

- `apt update`: 更新软件包列表，以获取最新的软件包信息

- `apt install PACKAGE_NAME`: 安装一个特定的软件包

- `apt install --only-upgrade PACKAGE_NAME`: <u>升级已安装的软件包，而不安装新的依赖，适合保持系统依赖稳定</u>

- `apt search KEYWORD`: <u>搜索软件包</u>

- `apt show PACKAGE_NAME`: 显示软件包的详细信息

- `apt policy PACKAGE_NAME`: 显示软件包的安装策略和可用版本

- `apt list PACKAGE_NAME`: 快速查询包是否存在，是否安装以及版本信息

  `apt list --installed`: 列出所有已安装的软件包

  `apt list --upgradable`: 列出所有可以升级的软件包

- `apt purge PACKAGE_NAME`: <u>完全卸载一个软件包</u>，包括其配置文件（比 `remove` 更彻底）

- `apt autoremove`: 删除那些**曾被自动安装，但现在不再被任何已安装软件依赖**的包

  通常配合 `apt purge` 一起使用

- `apt remove PACKAGE_NAME`: 卸载一个特定的软件包

  `apt autoremove --dry-run`: 模拟执行自动卸载，查看哪些包会被删除

  `apt autoremove --purge`: 自动删除不再需要的包，并清除其配置文件

- `apt clean`: 清理下载的软件包文件

- `apt autoclean`: 清理过期的软件包文件

- `apt upgrade`: 升级所有已安装的软件包到最新版本

- `apt-mark showauto`: 显示所有自动安装的软件包

### update-alternatives

`update-alternatives` 是一个用于管理系统中多个软件版本的工具

#### 常用命令

- `update-alternatives --config <name>`: 选择某个软件的默认版本

- `update-alternatives --set <name> <path>`: 设置某个软件的默认版本

- `update-alternatives --display <name>`: 显示某个软件的所有可用版本

- `update-alternatives --query <name>`: 以机器可读格式显示

- `update-alternatives --list <name>`: 以机器可读格式显示

- `update-alternatives --remove <name> <path>`: 删除某个软件的某个版本

- `update-alternatives --install <link> <name> <path> <priority>`: 添加一个新的软件版本
  - `<link>`: 符号链接的路径

  - `<name>`: 软件的名称

  - `<path>`: 软件的实际路径

  - `<priority>`: 优先级，数字越大优先级越高

#### 使用示例

```bash
# 添加 PHP 7.4
sudo update-alternatives --install /usr/bin/php php /usr/bin/php7.4 74
# 添加 PHP 8.0
sudo update-alternatives --install /usr/bin/php php /usr/bin/php8.0 80
# 列出所有 PHP 版本
update-alternatives --display php
# 选择默认的 PHP 版本（会列出所有可用版本，可以选择一个）
sudo update-alternatives --config php
# 设置默认的 PHP 版本（假设你想设置 PHP 8.0 为默认版本）
sudo update-alternatives --set php /usr/bin/php8.0
```

## 服务管理

### systemctl 服务管理

systemd 是一个 init 系统和系统管理守护进程，用于启动、停止和管理系统中的各种服务和进程。

`systemctl` 是一个 Linux 系统中用于管理 systemd 服务的命令行工具。

**systemd 服务配置文件**

- `/etc/systemd/system/*.service`: 系统服务目录

- `/lib/systemd/user/*.service`: 系统用户服务目录

- `/usr/lib/systemd/system/*.service`: 用户服务目录

#### 创建服务文件

通过创建一个新的 `.service` 文件来创建一个新的服务。

之后就可以通过`systemctl`命令来管理这个服务了，设置开机启动等。

下面是创建一个 PHP-FPM 服务的示例:

```bash
[Unit]
Description=The PHP FastCGI Process Manager
After=network.target

[Service]
Type=simple
ExecStart=/www/server/php/74/sbin/php-fpm --nodaemonize --fpm-config /www/server/php/74/etc/php-fpm.conf
ExecReload=/bin/kill -USR2 $MAINPID
PrivateTmp=false
PIDFile=/www/server/php/74/var/run/php-fpm.pid

[Install]
WantedBy=multi-user.target
```

- `[Unit]` 部分包含了服务的描述和启动顺序。

- `[Service]` 部分包含了服务的类型、启动命令、重载命令、私有临时目录和 PID 文件。
  - `Type=simple` 表示服务类型，还可以设置为 `forking`、`oneshot`、`dbus`、`notify` 或 `idle`。

    `simple` 是最常用的类型，表示服务是一个简单的进程

    `forking` 适用于那些会在启动时分叉出子进程的服务，比如传统的守护进程

    `oneshot` 只运行一次的任务，比如初始化脚本

    `dbus` 适用于那些通过 D-Bus 进行通信的服务

    `notify` 适用于那些可以向 systemd 发送通知的服务

    `idle` 适用于那些在空闲时运行的服务

  - `ExecStart` 是服务的启动命令。

  - `ExecReload` 是服务的重载命令。

  - `PrivateTmp=true` 表示服务使用私有的临时目录

    **注意**: 意味着为该服务创建一个私有的临时目录，这个目录对服务进程是可见的，但对其他进程是隔离的

    如果服务有用到临时文件，可以设置为`false`，这样可以避免权限问题。

  - `PIDFile` 是服务的 PID 文件，确保 systemd 可以正确地跟踪服务的 PID。

    在这里，确保路径与 PHP-FPM 配置文件中的 `pid` 配置项一致。

- `[Install]` 部分包含了服务的启动级别。

创建好服务文件后，需要重新加载 systemd 配置。

```bash
systemctl daemon-reload
```

#### systemctl 常用命令

- `systemctl start <SERVICE_NAME>`: 启动服务

- `systemctl stop <SERVICE_NAME>`: 停止服务

- `systemctl restart <SERVICE_NAME>`: 重启服务

- `systemctl daemon-reexec`: 重新执行 systemd

  重新启动 systemd 进程本身，通常用于更新 systemd 二进制文件后

- `systemctl daemon-reload`:<u> 重新加载 systemd</u>

  更新内部配置缓存，不会重新启动或者加载服务

- `systemctl reload <SERVICE_NAME>`: 重新加载配置

  不会重启服务，需要服务支持

- `systemctl status <SERVICE_NAME>`: 查看服务状态

- `systemctl enable <SERVICE_NAME>`: 启用服务

  `systemctl enable --now <SERVICE_NAME>` <u>启用并立即启动服务</u>（无需再执行一次 `start` 命令）

- `systemctl disable <SERVICE_NAME>`: 禁用服务

- `systemctl is-enabled <SERVICE_NAME>`: 查看服务是否启用

- `systemctl cat <SERVICE_NAME>`: <u>查看服务的配置文件</u>

- `systemctl edit <SERVICE_NAME>`: 编辑服务的配置文件(会在 `/etc/systemd/system/` 下创建一个覆盖文件)

- `systemctl mask <SERVICE_NAME>`: 禁用并屏蔽服务，防止被启动

- `systemctl unmask <SERVICE_NAME>`: 取消屏蔽服务

- `systemctl list-unit-files --type=service | grep enabled`: 查看所有已启用的服务

- `systemctl list-unit-files --type=service | grep disabled`: 查看所有已禁用的服务

- `systemctl list-units --type=service`: <u>列出所有服务</u>

  `systemctl list-units --type=service | grep fpm` 列出 php-fpm 服务

- `systemctl list-units --type=service --state=running`: 列出所有正在运行的服务

- `systemctl list-dependencies <SERVICE_NAME>`: 查看服务的依赖关系

- `journalctl -u <SERVICE_NAME> -f` <u>用于查看实时日志</u>

  `journalctl -u <SERVICE_NAME> --lines=100` 用于查看最近 100 行日志

- `journalctl -u <SERVICE_NAME>`: 查看服务的日志

  `journalctl` 命令用于查看系统日志，`-u` 参数用于指定服务名称

#### service 命令

在一些较旧的 Linux 发行版中，`systemctl` 命令可能不可用，这时可以使用 `service` 命令来管理服务

- `service <SERVICE_NAME> start`: 启动服务

- `service <SERVICE_NAME> stop`: 停止服务

- `service <SERVICE_NAME> restart`: 重启服务

- `service <SERVICE_NAME> status`: 查看服务状态

- `service <SERVICE_NAME> reload`: 重新加载服务配置

- `service <SERVICE_NAME> enable`: 启用服务

- `service <SERVICE_NAME> disable`: 禁用服务

#### 确认当前系统使用的服务管理器

可以通过命令 `ps -p 1 -o comm=` 来确认当前系统使用的服务管理器，输出：

- `systemd`：表示系统是使用 systemd（支持 systemctl）
- `init` 或 `upstart`：表示是老式的 SysVinit / Upstart

#### 常用服务名称

以下是一些常用的 Web 服务以及它对应的服务名称

- Nginx: nginx

- Apache: httpd and apache2

- MySQL: mysqld or mysql

- PHP-FPM: php-fpm

- Redis: redis

- Memcached: memcached

### systemd timer 定时任务单元

`systemd timer` 本质上是 **systemd 的“定时任务单元（unit）”**，和 cron 类似，但功能更强、管理更统一。

每一个定时任务由 **两个文件**组成：

| 类型       | 文件后缀           | 作用                   |
| ---------- | ------------------ | ---------------------- |
| `.timer`   | 定义触发时间、频率 | 比如 `certbot.timer`   |
| `.service` | 定义要执行的动作   | 比如 `certbot.service` |

`timer` 定时触发对应的 `service`。
举例：`certbot.timer` → 启动 `certbot.service`。

**systemd 的配置分为三层（从高优先级到低）**

| 目录路径                                             | 说明                                    |
| ---------------------------------------------------- | --------------------------------------- |
| `/etc/systemd/system/`                               | 用户或管理员自定义的 unit（最高优先级） |
| `/run/systemd/system/`                               | 系统运行时生成的 unit（临时）           |
| `/usr/lib/systemd/system/` 或 `/lib/systemd/system/` | 软件包默认安装的 unit（原始定义）       |

> [!TIP]
> 如果 Service 中没有指定 `User=`，默认就是 root 用户运行。

#### systemctl 常用命令

- `systemctl list-timers`: 列出所有定时任务

- `systemctl cat <SERVICE_NAME>.timer`: 查看定时任务配置文件

#### Certbot 的典型 Timer 定义

```bash
# /lib/systemd/system/certbot.timer
[Unit]
Description=Run certbot twice daily

[Timer]
OnCalendar=*-*-* 00,12:00:00
RandomizedDelaySec=43200
Persistent=true

[Install]
WantedBy=timers.target
```

对应的 service：

```bash
# /lib/systemd/system/certbot.service
[Unit]
Description=Certbot
Documentation=file:///usr/share/doc/python-certbot-doc/html/index.html
Documentation=https://certbot.eff.org/docs
[Service]
Type=oneshot
ExecStart=/usr/bin/certbot renew --no-random-sleep-on-renew --deploy-hook "systemctl reload nginx"
# pipx 全局安装的 certbot，通常需要使用 `/usr/local/bin/certbot` 来执行
#ExecStart=/usr/local/bin/certbot renew --no-random-sleep-on-renew --deploy-hook "systemctl reload nginx"
PrivateTmp=true
```

启用它：

```bash
sudo systemctl daemon-reload
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer

# 也可以立即执行服务
sudo systemctl start certbot.service
sudo systemctl status certbot.service
    # OR
    sudo journalctl -u certbot.service
```

### crontab 定时任务

crontab 是用来让使用者在固定时间或固定间隔执行程序之用，可以用于定期备份文件、清理日志、定时运行脚本等。

> [!WARNING] 注意
> 
> 服务器时区可能会不同（特别是用国外服务器时），所以需要确认服务器时区是否正确，否则定时任务可能不会按预期执行。

- crontab 的配置文件通常位于 `/etc/crontab` 或者 `/var/spool/cron` 目录中。

- 各个服务的定时任务配置文件通常位于 `/etc/cron.d` 目录中。

- 可以通过 `grep` 来查看**定时任务日志**来检查是否执行成功：
  - 在 `Ubuntu/Debian` 系统中，日志文件通常位于 `/var/log/syslog`

  - 在 `CentOS/RHEL` 系统中，日志文件通常位于 `/var/log/cron`

  - 如 `grep CRON /var/log/syslog` 可以查看定时任务的执行情况。

- 某些 Debian 安装不启用 rsyslog，而使用 `journald`。可以这样查看 cron 运行记录：
  - `journalctl -u cron`

  - `journalctl -u crond` (CentOS/RHEL)

  - `journalctl | grep CRON`

- 如果需要查看服务状态，可以使用以下命令：
  - `systemctl status crond` (CentOS6)

  - `systemctl status cron` (CentOS7+)

- 可以使用下面命令来查看所有用户的定时任务（最全）：

  ```bash
  for user in $(cut -f1 -d: /etc/passwd); do
    echo "==== user: $user ===="
    sudo crontab -l -u "$user" 2>/dev/null || echo "(no crontab or no permission)"
  done
  ```

#### crontab 基础命令

- `crontab`: 管理定时任务

  `-e` 编辑定时任务(修改后会自动生效，无需重启服务)

  `-l` 列出定时任务

  `-r` _清空定时任务(谨慎使用，推荐用`-e`来替代)_

  `-u user` 指定 `user` 的时程表，默认表示设定自己的时程表

- `MIN HOUR DOM MON DOW [USER] CMD`: 分别表示分钟、小时、日期、月份、星期，`*`表示任意时间。

  ```bash
  # ┌───────────── 分鐘   (0 - 59)
  # │ ┌─────────── 小時   (0 - 23)
  # │ │ ┌───────── 日     (1 - 31)
  # │ │ │ ┌─────── 月     (1 - 12)
  # │ │ │ │ ┌───── 星期幾 (0 - 7，0 是週日，6 是週六，7 也是週日)
  # │ │ │ │ │
  # * * * * * /path/to/command --your --parameter
  ```

#### 特殊规则

通常以`@`开头，以下是特殊规则及说明:

| 排程規則    | 說明                               |
| :---------- | :--------------------------------- |
| `@reboot`   | 每次重新開機之後，執行一次。       |
| `@yearly`   | 每年執行一次，亦即 `0 0 1 1 *`。   |
| `@annually` | 每年執行一次，亦即 `0 0 1 1 *`。   |
| `@monthly`  | 每月執行一次，亦即 `0 0 1 * *`。   |
| `@weekly`   | 每週執行一次，亦即 `0 0 * * 0`。   |
| `@daily`    | 每天執行一次，亦即 `0 0 * * *`。   |
| `@hourly`   | 每小時執行一次，亦即 `0 * * * *`。 |

例如每天執行一次，就可以這樣寫:

```bash
# 每天執行一次
@daily /home/user/script.sh --your --parameter
```

#### 使用示例

```bash
# 每分钟执行脚本
* * * * * /path/to/script.sh
# 每分钟执行脚本，并将输出和错误日志追加到指定文件
* * * * * /path/to/script.sh >> /var/log/tasks.log 2>&1
# 每隔 30 分钟执行脚本
*/30 * * * * /path/to/script.sh
# 每小时执行脚本
0 * * * * /path/to/script.sh
# 每天凌晨 3 点执行脚本
0 3 * * * /path/to/script.sh
# 每隔 3 小时执行脚本
0 */3 * * * /path/to/script.sh
# 每周一凌晨 2 点执行清理日志脚本
0 2 * * 1 /path/to/clean_logs.sh
# 每月 1 号凌晨 2 点执行脚本
0 2 1 * * /path/to/script.sh
# 每周一、三、五晚上 9 点 30 分执行脚本
30 21 * * 1,3,5 /path/to/script.sh
# 从早上 9 点到下午 6 点，凡遇到整点就执行
0 9-18 * * * /path/to/script.sh
# 系统启动时执行脚本
@reboot /path/to/script.sh
# 每天执行脚本
@daily /path/to/script.sh
```

### logrotate 日志文件管理

`logrotate` 是一个在 Linux 操作系统中用来管理日志文件的工具。`logrotate` 可以定期对日志文件进行压缩、删除、邮件通知等操作。

配置文件通常位于 `/etc/logrotate.conf` 和 `/etc/logrotate.d/` 目录中，系统管理员可以在这些配置文件中定义具体的日志轮换策略。

#### 日志目录的权限设置

确保日志目录和日志文件的权限正确，以便 `logrotate` 能够访问和修改它们，如果权限太宽，`logrotate` 可能会拒绝操作。

**推荐权限设置**:

假设 nginx 运行用户是 **www-data**：

```bash
chown root:www-data /www/wwwlogs
chmod 750 /www/wwwlogs
```

#### 标准的 `nginx` 日志轮换配置示例

```bash
/www/wwwlogs/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    dateext
    dateformat -%Y%m%d
    create 0640 www-data adm
    sharedscripts
    postrotate
        # check if nginx pid file exists
        if [ -f /run/nginx.pid ]; then
            # gracefully reload nginx to close old log files and reopen new ones
            kill -USR1 $(cat /run/nginx.pid)
        fi
    endscript
}
```

这个配置对 `/www/wwwlogs` 目录下的日志文件进行如下操作:

- `daily`: 每天轮换一次日志文件。

- `missingok`: 如果日志文件不存在，不会报错继续执行。

- `rotate 14`: 保留最近的 14 个日志文件，超出部分将被删除。

- `compress`: 轮换后的日志文件进行压缩。

- `delaycompress`: 延迟压缩到下次轮换时。

- `notifempty`: 如果日志文件为空，不进行轮换。

- `dateext`: 使用日期作为轮换文件的扩展名。

- `dateformat -%Y%m%d`: 指定日期格式为 `-YYYYMMDD`。

- `create 0640 www-data adm`: 创建新日志文件，权限设置为 0640，所有者为 www-data，所属组为 adm。

  `adm` 表示 `Administrator` 在Linux系统中是一个专门用于管理日志文件的用户组，通常具有读取日志文件的权限，但没有修改权限。

  这样设置可以确保日志文件的安全性，同时允许管理员查看日志内容。

- `sharedscripts`: 在日志文件轮换前后执行脚本。

- `postrotate` 到 `endscript`: 在日志文件轮换后执行的脚本，这里是重新加载 `nginx` 服务以使其使用新的日志文件。

#### 手动测试和执行 logrotate

- `logrotate -d /etc/logrotate.d/nginx`: 手动测试 logrotate 配置

  其中 `-d` (debug) 选项不会实际执行日志轮转，而是显示 logrotate 处理配置的调试信息。

- `logrotate -f /etc/logrotate.d/nginx`: 手动执行 logrotate

  `-f` (force) 选项会强制 logrotate 进行日志轮转，即使没有到达轮转的条件。

## 网络工具

### IP 指令获取本机的网络信息

`ip` 命令是一个用于显示和操作网络设备、路由、策略路由和隧道的工具，它可以用来代替传统的 `ifconfig` 命令。

**常用命令**

- `ip addr show`: 显示所有网络设备信息包括 IP 地址、MAC 地址等

  简写: `ip a`

- `ip route show`: 显示路由表信息

  简写: `ip r`

- `ip -s link show`: 显示网络设备的统计信息

  简写: `ip -s l`

  可以通过这个指令查看网络设备的接收和发送数据包的数量

### 使用 dig 查看域名解析信息

`dig` 是一个用于查询 DNS 信息的命令行工具，可以用于查看域名解析、MX 记录、NS 记录、A 记录、CNAME 记录等。

基础语法：`dig [选项] [域名] [记录类型] [@DNS服务器]`

#### 记录类型

- `NS`: 查询域名服务器记录

- `A`: 查询 IPv4 地址

- `AAAA`: 查询 IPv6 地址

- `MX`: 查询邮件交换记录

- `CNAME`: 查询别名记录

- `TXT`: 查询文本记录

- `SOA`: 查询起始授权记录

#### 使用案例

> 可以添加 `+short` 参数来简化输出结果

```bash
# 查询域名 www.example.com 的 A 记录（主机 IPv4 地址）
dig www.example.com A +short

# 查询 NS 记录（当前使用的 DNS 服务器）
dig example.com NS +short

# 查询特定 DNS 服务器的记录
dig example.com NS @8.8.8.8 +short

# 查看完整响应
dig example.com ANY

# 或者加 +noall +answer 精简显示答案部分
dig example.com +noall +answer

# 查看 DNS 解析过程（追踪）
dig example.com +trace
```

### 使用 netstat 查看网络连接信息

`netstat` 是一个用于显示网络连接信息的命令行工具，可以用于查看网络连接、路由表、接口统计等。

它支持多种参数，可以用于不同的网络连接信息查询，主要有:

- `-a`: 显示所有连接和监听端口

- `-n`: 以数字形式显示 IP 地址和端口号

- `-t`: 显示 TCP 连接

- `-u`: 显示 UDP 连接

- `-f`: 显示 FQDN

- `-p`: 显示进程 ID 和程序名称

- `-l`: 显示监听状态的连接

- `-r`: 显示路由表

- `-c`: 持续显示

- `-s`: 显示统计信息

- `-W`: 显示原始数据

- `-e`: 显示详细信息

- `-c`: 持续显示

我们可以利用这些参数来查看不同的网络连接信息，以下是一些常用的 `netstat` 命令示例:

- `netstat -anp | grep ':80' | wc -l`: 统计 80 端口连接数

- `netstat -anp | grep ':80' | grep ESTABLISHED | wc -l`: <u>统计已连接上的，状态为 ESTABLISHED 的 80 端口连接数</u>

- `netstat -n | awk '/^tcp/ {++S[$NF]} END {for (a in S) print a, S[a]}`: 统计 TCP 连接状态的类型和数量

- `netstat -ntu | awk '{print $5}' | cut -d: -f1 | sort | uniq -c | sort  -r -n`: 统计每个来源 IP 地址的连接数量

- `netstat -ntlp`: 显示所有监听的 TCP 端口和对应的进程

- `netstat -axu`: 显示所有活动的 UNIX 域套接字

- `netstat -natp`: 显示连接的进程 ID 和程序名称

- `netstat -nr`: 显示路由表

### 分析 Nginx 日志文件

Nginx 的访问日志文件通常位于 `/var/log/nginx/access.log`。

#### 获取 Nginx 服务流量消耗信息

可以通过查看 Nginx 的访问日志来获取服务器流量消耗信息。

**查看今日流量总量**

```bash
awk '{sum += $10} END {
    if (sum >= 1073741824)
        printf "Total Traffic: %.2f GB\n", sum/1073741824;
    else if (sum >= 1048576)
        printf "Total Traffic: %.2f MB\n", sum/1048576;
    else if (sum >= 1024)
        printf "Total Traffic: %.2f KB\n", sum/1024;
    else
        printf "Total Traffic: %.2f B\n", sum;
}' /var/log/nginx/access.log
```

**统计今日流量消耗前 20 的 IP 地址**

```bash
awk '{print $1, $10}' /var/log/nginx/access.log | \
awk '{a[$1]+=$2} END {for (i in a) print i, a[i]}' | \
sort -nrk2 | head -20 | \
awk '{
    if ($2 >= 1073741824)
        printf "%s %.2f GB\n", $1, $2/1073741824;
    else if ($2 >= 1048576)
        printf "%s %.2f MB\n", $1, $2/1048576;
    else if ($2 >= 1024)
        printf "%s %.2f KB\n", $1, $2/1024;
    else
        printf "%s %.2f B\n", $1, $2;
}'
```

**查看今日流量消耗前 20 的 URL**

```bash
awk '{print $7, $10}' /var/log/nginx/access.log | \
awk '{a[$1]+=$2} END {for (i in a) print i, a[i]}' | \
sort -nrk2 | head -20 | \
awk '{
    if ($2 >= 1073741824)
        printf "%s %.2f GB\n", $1, $2/1073741824;
    else if ($2 >= 1048576)
        printf "%s %.2f MB\n", $1, $2/1048576;
    else if ($2 >= 1024)
        printf "%s %.2f KB\n", $1, $2/1024;
    else
        printf "%s %.2f B\n", $1, $2;
}'
```

#### 获取 Nginx 服务访问量信息

可以通过分析 Nginx 的访问日志来获取访问量信息。

**查看今日访问总量**

```bash
awk '{print $1}' /var/log/nginx/access.log | sort | uniq | wc -l
# 统计每个 IP 请求了多少次
awk '{a[$1]++} END {for (i in a) print i, a[i]}' /var/log/nginx/access.log | \
sort -nrk2 | head
```

_统计的是不同 IP 地址的访问量，如果要统计行数，可以去掉 `sort` 和 `uniq`，直接使用 `wc -l`_

**统计访问路径、UV、流量**（输出字段依次为：`URL 访问次数 UV 流量`）

```bash
# 统计路径、UV、流量
awk '
{
    uri=$7
    ip=$1
    bytes=$10

    count[uri]++
    traffic[uri]+=bytes

    if (!seen[uri,ip]++) {
        uv[uri]++
    }
}
END {
    for (u in count) {
        printf "%s %d %d %d\n",
            u,
            count[u],
            uv[u],
            traffic[u]
    }
}' /var/log/nginx/access.log | sort -nrk4 | head -n 20

# 如果需要格式化，还可以再加一层 awk 来格式化流量单位
{original code} | \
awk '
function human(x) {
    if (x >= 1073741824)
        return sprintf("%.2f GB", x/1073741824)
    else if (x >= 1048576)
        return sprintf("%.2f MB", x/1048576)
    else if (x >= 1024)
        return sprintf("%.2f KB", x/1024)
    else
        return sprintf("%.2f B", x)
}

{
    printf "%-50s PV=%-8d UV=%-8d Traffic=%s\n",
        $1,
        $2,
        $3,
        human($4)
}'
```

**查看排名前 10 的访问路径**

```bash
awk '{print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -nr | head -n 10
```

**查看返回码为 404 的请求路径，并统计数量**

Nginx 默认日志格式中，`$9` 为状态码，`$7` 为请求路径，可以据此过滤和统计。

```bash
# 统计所有 404 请求路径的数量，按次数降序排列
awk '$9==404 {print $7}' /var/log/nginx/access.log | sort | uniq -c | sort -nr

# 统计 404 请求的总次数
awk '$9==404' /var/log/nginx/access.log | wc -l
```

**统计以 `/f?` 开头的访问路径**

```bash
awk '$7 ~ /^\/f\?/' /var/log/nginx/access.log | wc -l
```

#### 耗时统计及分析

默认情况下，Nginx 的访问日志格式中并不包含请求的耗时信息。
要实现耗时统计，需要在 Nginx 的配置文件中添加 `$request_time` 变量。

我们可以修改日志格式支持耗时分析，比如在 `nginx.conf` 的 `http` 块中添加：

```nginx
log_format timed_combined '$remote_addr - $remote_user [$time_local] '
                          '"$request" $status $body_bytes_sent '
                          '"$http_referer" "$http_user_agent" '
                          '$request_time';
```

然后在 `http` 或 `server` 或 `location` 中加上：

```nginx
access_log /var/log/nginx/access.log timed_combined;
```

**分析“哪个接口最慢”了**

```bash
awk '{print $(NF-1), $7}' /var/log/nginx/access.log | \
awk '{sum[$2]+=$1; count[$2]++} END {for (url in sum) print sum[url]/count[url], count[url], url}' | \
sort -nr | head -20
```

**查看平均耗时>0.2 秒的接口**

```bash
awk '{print $(NF-1), $7}' /var/log/nginx/access.log | \
awk '{sum[$2]+=$1; count[$2]++} END {for (url in sum) if (sum[url]/count[url] > 0.2) print sum[url]/count[url], count[url], url}' | \
sort -nr
```

**显示“总耗时”**

```bash
awk '{print $(NF-1), $7}' /var/log/nginx/access.log | \
awk '{sum[$2]+=$1; count[$2]++} END {for (url in sum) print sum[url], sum[url]/count[url], count[$2], url}' | \
sort -nr
```

输出字段依次为：`总耗时 平均耗时 访问次数 URL`。

#### 分析已压缩的日志文件

如果日志文件是经过压缩的，可以使用`zcat`命令来查看日志文件内容。

比如我想查看 `access.log-20241029.gz` 中的 IP 为 `192.168.1.1` 的访问记录，可以使用以下命令:

```bash
zcat access.log-20241029.gz | \
grep "192.168.1.1" | awk '{print $7}' | sort | uniq -c | sort -nr | head -n 50
```

这条命令会筛选指定 IP 地址的访问日志，并提取出所有路径，然后统计每个路径的**访问次数**并按照访问次数进行降序排列

### 使用 cURL 或者 wget 下载文件

#### 使用 cURL

cURL 是一个用于传输数据的命令行工具，支持多种协议，如 HTTP、HTTPS、FTP 等。

`cURL` 命令的基本用法是:

```bash
curl [options] [URL]
```

常用的 `cURL` 参数有：

- `-I` <u>只显示响应头</u>

- `-x` 设置代理

- `-X` 指定请求方法

- `-f` 等同于 `--fail`，发生错误时，不写文件而是返回非零退出码

  通过添加这个参数可以避免这种“错误内容”被保存。

- `-L` 跟踪重定向，如果请求的 URL 有重定向，会继续请求重定向后的 URL

- `-J` 下载文件时使用文件名中的描述信息

- `-o` 指定保存文件名

  如: `curl -o filename http://example.com/file.zip` 下载文件并保存为 filename

- `-O` 将下载的内容保存到文件，文件名为 URL 的最后部分

- `-s` 静默模式

- `-S` 显示错误信息

- `-v` <u>显示详细信息</u>

  会包含 IP 地址、请求头、响应头等信息

- `-k` <u>忽略 SSL 证书验证错误</u>，并继续访问 HTTPS 站点

- `-H "Header: Value"` 添加自定义请求头

- `-e http://zx6.ru` 设置 HTTP Referer 为 `http://zx6.ru`

- `-A "Xenu Link Sleuth/1.3.8"` 设置 User-Agent

常见使用案例:

```bash
# 下载文件并保持原始文件名
curl -f -SOJL https://example.com/file

# 发送 POST 请求并只显示响应头
curl -I -X POST https://example.com

# 快速检查网站是否可用
curl -sSf https://example.com

# 自定义请求头
curl \
  -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)" \
  -H "Referer: https://example.com/" \
  "https://target.com/resource.jpg?t=1234567890"
```

> [!Warning]
>
> 如果下载地址中包含参数，`&` 符号会被误解为 shell 的参数分隔符，需要使用引号将整个 URL 包围起来。

#### wget 下载文件

`wget` 是一个用于下载文件的命令行工具，支持 HTTP、HTTPS 和 FTP 协议。

`wget` 命令的基本用法是:

```bash
wget [options] [URL]
```

常用的 wget 参数有:

- `-O`: 指定下载文件的名称

- `-P`: 指定下载目录

- `-c`: 断点续传

- `-b`: 后台下载

- `-q`: 安静模式，不输出下载进度

- `-t`: 重试次数

- `-T`: 超时时间

- `-i`: 从文件中读取下载地址（后面跟文件，里面都是 url，以行分割）

- `-r`: 递归下载

常见使用案例:

```bash
# 下载文件并指定文件名
wget -O filename https://example.com/file

# 下载文件并指定保存目录
wget -P /path/to/dir https://example.com/file

# 下载多个文件
wget -i filelist.txt

# 完整备份一个网站供离线查看
wget -r -p -k -np https://example.com
```

- `-p`（page requisites）下载网页显示所需的所有资源（图片、CSS、JS）

- `-k`（convert links）把网页中的链接改为本地相对路径，使离线浏览更方便

- `-np`（no parent）防止回到上级目录，只下载目标网站内的内容

### 多线程下载

#### 方法 1：使用 `curl` 并行下载多个分片

你可以使用 `curl` 的 `--range` 选项手动分段下载，并使用 `xargs` 或 `&` 进行并行处理：

```bash
seq 0 4 | xargs -n 1 -P 5 -I {} curl -o part_{}.tmp -L -r $(( {} * 1000000 ))-$(( {} * 1000000 + 999999 )) "https://example.com/largefile"
```

- `seq 0 4`：创建 5 个并行任务，每个任务处理 1 MB（可调整）。
- `-P 5`：并行运行 5 个 `curl` 进程。
- `-r start-end`：使用 `--range` 选项请求特定的字节范围。
- `part_{}.tmp`：保存不同分片的文件，稍后需要合并。

合并文件：

```bash
cat part_*.tmp > final_file && rm part_*.tmp
```

#### 方法 2：使用 `aria2c`（推荐）

如果需要更高效的多线程下载，`aria2c` 是一个更好的选择：

```bash
aria2c -x 10 -s 10 "https://example.com/largefile"
```

- `-x 10`：使用 10 个连接。
- `-s 10`：分 10 片下载，提高下载速度。

#### 方法 3：使用 `wget` 进行分段下载

`wget` 也支持断点续传和多连接下载：

```bash
wget -c --limit-rate=500k --tries=3 --progress=bar "https://example.com/largefile"
```

### 测试是否可以远程连接某网站

可以通过自带的连接工具，比如使用`wget`来下载页面内容。

```bash
wget -p http://site.com
```

- `P` 参数表示下载页面的所有资源

或者使用`curl`命令，可以查看响应头信息

```bash
time curl -I http://yourpage.com
```

- `-I` 参数表示只显示响应头信息

### 查询域名解析的 IP 地址

有多个命令都可以查询域名解析的 IP 地址：

- `curl -v https://ipv4.icanhazip.com`: 查看网页详细信息，会包括服务的 ip 地址

  `https://ipv4.icanhazip.com` 是一个返回访问者 IP 地址的网站，用这个可以查询到本机的 IP 地址

- `nslookup example.com`: 查询 DNS 记录

  默认情况下会查询 A 记录，通过添加 `-type` 参数可以查询其他类型的 DNS 记录

  `-type=A` 参数可以查询 A 记录

  `-type=TXT` 参数可以查询 TXT 记录

  `-type=CNAME` 参数可以查询 CNAME 记录

  `-type=any` 参数可以查询所有类型的 DNS 记录

- `dig example.com`: 更强大的 DNS 查询工具，适合高级用户

  `-A` 参数可以只查看 A 记录

- `host example.com`: 查询域名的 host 记录，包括 A 记录和 MX 记录

- `ping example.com`: 虽然主要功能是测试连通性，但它会解析并显示域名对应的 IP 地址

如果系统中没有这些命令，可以手动安装（比如最小化安装的系统）：

- `yum install bind-utils`: CentOS，安装后就可以使用 `nslookup` 和 `dig` 命令

  `apt install dnsutils`: Ubuntu/Debian

- `yum install inetutils`: CentOS/Ubuntu/Debian，安装后就可以使用 `host` 命令

- `yum install iputils`: CentOS，安装后就可以使用 `ping` 命令

  `apt install iputils-ping`: Ubuntu/Debian

### 禁止 PING 命令请求

**通过修改 sysctl 配置**

`/etc/sysctl.conf` 保存了系统的内核参数配置，可以通过修改这个文件来禁止 ICMP 请求。

```bash
echo "net.ipv4.icmp_echo_ignore_all = 1" >> /etc/sysctl.conf
# 使配置生效
sysctl -p
```

## SSL 证书

### 查看网站 SSL 证书信息

#### 查看网站证书详情

可以使用`openssl`来模拟请求，查看证书详细信息:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null
```

- `echo` 命令用于向管道发送空字符串，给 `openssl` 命令提供输入，避免命令等待挂起

  默认情况下 `openssl s_client` 命令会等待用户输入，否则连接会挂起，通过 `echo` 命令可以避免这种情况

- `-connect` 要访问的目标地址和<u>端口</u>，如果是远程的话，需要替换为远程地址，可以为域名或者 IP 地址

- `-servername` 指定 SNI（访问的域名），**可以省略**，用于多域名证书场景

**常用扩展：仅查看有效期**

```bash
echo | openssl s_client -connect localhost:443 -servername your_domain.com 2>/dev/null | openssl x509 -noout -dates
```

返回结果包括：

- `notBefore` 证书的生效日期

- `notAfter` 证书的过期日期

- `subject` 证书签发对象（CN 为主域名）

  `CN` 表示证书的主要域名，如果是通配符证书，会显示 `*.domain.com`

- `subjectAltName` 证书覆盖的子域名

#### 查看本地证书文件信息

如果是本地证书，可以直接查看证书信息：

```bash
openssl x509 -in /path/to/fullchain.pem -noout -dates
```

- `x509` 表示查看证书信息

- `-in` 指定证书文件，可以是 `.crt`、`.cer`、`.pem` 等格式的证书文件

- `-noout` 不显示证书信息

- `-dates` 查看证书有效期

  还支持其它参数：

  `-issuer` 显示颁发者信息

  `-subject` 显示证书的签发对象（Common Name, CN）

  `-text` 显示证书的详细信息

**查看 CSR（证书请求）内容**

可验证 CSR 中的域名和组织信息是否正确：

```bash
openssl req -in server.csr -noout -text
```

### 管理与处理证书文件

#### 合并证书链生成 `fullchain.pem`

如果证书由多个文件组成（主证书 + 中间证书）：

```bash
# 顺序必须正确：主证书在前，中间证书在后
cat certificate.txt certificate_chain.txt > fullchain.pem
```

#### 去除私钥密码保护（解密私钥）

如果私钥文件开头是：

```bash
-----BEGIN ENCRYPTED PRIVATE KEY-----
```

说明私钥被密码保护，Nginx 启动时会要求输入密码。
可以用以下命令解密：

```bash
openssl rsa -in private_key.txt -out privkey.key
```

#### 将 .pfx \/ .p12 转换为 Nginx 可用格式

`.pfx` 文件是一个打包容器文件，可以把私钥、服务器证书和中间证书打包成为一个二进制文件，还能设置访问密码。

```bash
# 提取私钥
openssl pkcs12 -in cert.pfx -nocerts -out private_encrypted.key

# 去除密码保护
openssl rsa -in private_encrypted.key -out privkey.pem

# 提取证书
openssl pkcs12 -in cert.pfx -clcerts -nokeys -out certificate.crt

# 提取中间证书链
openssl pkcs12 -in cert.pfx -cacerts -nokeys -out ca_bundle.crt

# 合并证书链
cat certificate.crt ca_bundle.crt > fullchain.pem
```

#### 转换 PEM 与 DER 格式

PEM 是 Base64 文本格式，常见于 `Linux` 服务器，DER 是二进制格式，常见于 `Windows / Java`，两者代表同样的证书内容，只是存储方式不同，可以互相转换：

```bash
# PEM → DER
openssl x509 -outform der -in cert.pem -out cert.der
# DER → PEM
openssl x509 -inform der -in cert.der -out cert.pem

# 对于私钥文件同理
# PEM → DER
openssl rsa -in private.pem -outform der -out private.der
# DER → PEM
openssl rsa -inform der -in private.der -out private.pem
```

### openssl 创建自签名证书

如果你想要在本地搭建一个 HTTPS 服务器，可以使用 openssl 来创建自签名证书，适合在本地测试或内部 HTTPS 环境使用：

```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /path/to/dummy.key \
    -out /path/to/dummy.crt \
    -subj "/CN=localhost"
```

- `req` 请求生成证书

- `-x509` 生成自签名证书

- `-nodes` 生成无密码证书

- `-days 365` 证书有效期

- `-newkey rsa:2048` 生成 2048 位的 RSA 密钥

- `-keyout` 指定私钥文件

- `-out` 指定证书文件

- `-subj` 指定证书的主题，这里指定为 localhost

### 其它常见 OpenSSL 用法

> OpenSSL = 一套开源的密码学库 + 一个命令行工具。
>
> RSA 是一种非对称加密算法，常用于生成公钥和私钥。

```bash
# 检查证书与私钥是否匹配，两个 MD5 结果相同表示匹配
openssl x509 -noout -modulus -in fullchain.pem | openssl md5
openssl rsa  -noout -modulus -in privkey.pem   | openssl md5

# 检查证书过期时间
openssl x509 -enddate -noout -in fullchain.pem

# 生成随机密码
openssl rand -base64 16

# 生成 RSA 私钥（传统 RSA 私钥格式，PKCS#1）
openssl genrsa -out rsa_private_key.pem 2048
  # 如果需要生成 PKCS#8 格式的私钥，可以使用：
  openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa_private_key_pkcs8.pem
  # 或者直接将传统 RSA 私钥转换为 PKCS#8 格式：
  openssl pkcs8 -topk8 -inform PEM -outform PEM -in rsa_private_key.pem -out rsa_private_key_pkcs8.pem -nocrypt
# 根据私钥生成公钥
openssl pkey -in rsa_private_key.pem -pubout -out rsa_public_key.pem
  # 或者使用传统 RSA 命令生成公钥
  openssl rsa -in rsa_private_key.pem -pubout -out rsa_public_key.pem
# 查看私钥信息
openssl pkey -in rsa_private_key.pem -text -noout

# 计算文件的 SHA256 哈希值
openssl dgst -sha256 filename
```

### 使用 certbot 申请证书

> 官方文档: [Certbot documentation](https://eff-certbot.readthedocs.io/en/stable/)

Certbot 是官方推荐的工具，用于与 Let's Encrypt 通信并申请证书。

Let's Encrypt 提供了多种验证方法，以下是最常用的两种：

- **HTTP-01 验证**: Certbot 会在服务器上创建一个临时文件，这个文件会放在网站根目录下的 `.well-known/acme-challenge/` 路径下。

  Let's Encrypt 会通过 `HTTP` 请求验证该文件。

- **DNS-01 验证**: 你需要在域名的 DNS 管理系统中添加特定的 TXT 记录，这种方式适合没有 HTTP 服务或自动化时。

#### 使用 HTTP-01 验证方式申请证书

> 我写了个脚本用于自动申请证书，具体可看：[auto_get_ssl_cert.sh](https://github.com/ethanaicode/debian-ubuntu-webserver-setup/blob/main/script/auto_get_ssl_cert.sh)

通过简单的一条命令就可以申请证书:

```bash
sudo certbot certonly --webroot -w /var/www/html -d example.com -d www.example.com
```

它会在 `/var/www/html` 目录下创建一个临时文件，然后 Let's Encrypt 会通过 HTTP 请求验证该文件。

- `certonly`: 仅生成证书，不安装证书

- `--webroot`: 指定 webroot 验证方式

- `-w /var/www/html`: 指定 webroot 路径

- `-d example.com -d www.example.com`: 指定申请证书的域名

  <u>可以同时为多个域名申请证书，</u>只需要在 `-d` 参数后面添加域名即可，会生成一个包含所有域名的证书。

**自动化证书申请**

如果希望通过脚本来自动化证书管理，可以使用 `--non-interactive` 参数，它会自动应答所有问题。

```bash
sudo certbot certonly \
    --webroot -w /var/www/_letsencrypt \
    -d example.com -d www.example.com \
    -m 'you_name@email.com' \
    -n \
    --agree-tos \
    --quiet
```

- `-n`: 非交互模式

- `-m`: 指定邮箱地址

- `--agree-tos`: 同意 Let's Encrypt 的服务条款

- `--quiet`: 静默模式，不输出冗余信息，**别用，否则啥消息也没有，除非在脚本中使用**

#### 使用 DNS-01 验证方式申请证书

如果无法通过 HTTP-01 验证方式申请证书，可以使用 DNS-01 验证方式，可以避免对服务器的要求。

```bash
sudo certbot certonly --manual \
    --preferred-challenges dns \
    -d example.com -d "*.example.com" \
    -m "you_name@email.com" \
    --agree-tos
```

- `--manual`: 手动验证方式

- `--preferred-challenges dns`: 指定使用 DNS-01 验证方式

申请过程中，Certbot 会提示你添加一个 TXT 记录到你的 DNS 配置中，你需要登录到你的域名管理系统，添加该 TXT 记录，然后等待 DNS 记录生效后，按回车继续。

不要急着在 Certbot 界面按回车，宁愿多等一会儿，以确保生效。

如果想要验证是否已经生效，可以使用在线工具来查看结果，例如：

```bash
https://toolbox.googleapps.com/apps/dig/#TXT/_acme-challenge.example.com
```

**自动化证书申请**

可以结合插件，通过自动设置 DNS 记录来实现自动化申请证书。

为了方便使用插件，可以通过 pipx 全局安装的 certbot 来管理证书。

这里以 Aliyun DNS 插件为例：

```bash
# 如果之前通过 apt 安装过 certbot，建议先卸载，避免混用
sudo apt purge certbot -y

# 安装 pipx（系统级）
sudo apt update
sudo apt install python3-pip pipx -y

# 使用系统级 pipx 目录，用 pipx 的「全局路径」安装 certbot
sudo PIPX_HOME=/opt/pipx \
     PIPX_BIN_DIR=/usr/local/bin \
     pipx install certbot

# 注入阿里云 DNS 插件（重点）
sudo PIPX_HOME=/opt/pipx \
     PIPX_BIN_DIR=/usr/local/bin \
     pipx inject certbot certbot-dns-aliyun

# 验证插件是否安装成功（确认可以看到 dns-aliyun）
sudo certbot plugins

# 创建阿里云 API 配置文件
sudo mkdir -p /etc/letsencrypt
sudo vim /etc/letsencrypt/aliyun.ini
# 写入下面内容
dns_aliyun_access_key = your_access_key_id
dns_aliyun_access_key_secret = your_access_key_secret
# 保存后修改权限，防止被其他用户读取
sudo chmod 600 /etc/letsencrypt/aliyun.ini

# 申请证书(支持通配符)
sudo certbot certonly \
  --authenticator dns-aliyun \
  --dns-aliyun-credentials /etc/letsencrypt/aliyun.ini \
  --email admin@example.com \
  --agree-tos \
  --no-eff-email \
  -d example.com \
  -d "*.example.com"
```

之后可以修改对应的定时任务来实现自动续期，并重启 Nginx 服务（参考[Systemd Timer 定时任务单元](#systemd-timer-定时任务单元)部分的案例）。

**注意**：通过 pipx 全局安装的 certbot，可能并不会自动创建 systemd 定时任务，可以手动创建一个 systemd 定时任务来实现自动续期。

#### 定时任务自动续期证书

> 官方自动续期参考教程：[https://certbot.org/renewal-setup](https://certbot.org/renewal-setup)
>
> 我写了个脚本用于自动处理续期证书并同步，具体可看：[auto_certbot_sync.sh](https://github.com/ethanaicode/debian-ubuntu-webserver-setup/blob/main/script/auto_certbot_sync.sh)
>
> 不推荐！！请使用官方推荐的 `systemd` 定时任务方式，并使用 `--deploy-hook` 参数来处理续期后的操作

Certbot 安装后<u>通常会自动添加一个 systemd 定时任务</u>，你可以使用以下命令查看：

```bash
systemctl list-timers | grep certbot
```

如果希望临时禁止自动更新（不推荐），可以使用以下命令：

```bash
# 禁用 systemd timer（阻止自动触发，现在新系统一般都是这种方式）
sudo systemctl stop certbot.timer
sudo systemctl disable certbot.timer

# 或移除 /etc/cron.d 中的 certbot 条目（编辑删除，旧系统可能会用这种方式）
sudo vim /etc/cron.d/certbot
```

#### 续期后自动重启 nginx 服务

Certbot 的续期配置文件里支持加入钩子脚本，我们可以利用 `deploy_hook`，在证书续期成功后重启 Nginx 服务：

```bash
# 打开全局配置文件
/etc/letsencrypt/cli.ini
# 写入下面内容
# Reload nginx to apply new certificate after renewal
deploy_hook = systemctl reload nginx
```

这样所有的 certbot 续期操作成功后，都会自动重载 Nginx 服务，使新的证书生效。

可以用下面命令来检测是否生效：

```bash
sudo certbot renew --cert-name example.com --deploy-hook 'systemctl reload nginx' --dry-run
# 之后就可以通过查看日志来确认是否执行了 reload 操作
# 会出现语句类似：skipping deploy hook command: systemctl reload nginx
tail -n 50 /var/log/letsencrypt/letsencrypt.log
```

**不想全局生效的话**

也可以在申请证书时通过 `--deploy-hook` 参数来设置。

如果已经申请过证书，可以通过强制续期指定证书时，添加 `--deploy-hook` 参数来实现。

_ai 可能会告诉你，通过修改 `/etc/letsencrypt/renewal/www.example.com.conf` 来实现，实测是不行的，这个文件是 certbot 自动生成的，当续期时都会重新生成并覆盖_

**注意**：在 `/etc/letsencrypt/renewal/www.example.com.conf` 文件中，即使你使用的是 `--deploy-hook` 参数，也会被记录为 `renew_hook =`，官方解释是因为 Certbot 历史上只有 `renew_hook`，为了保持旧版本兼容性而保留的行为。

#### 管理证书命令

- `certbot certificates`: <u>查看所有证书</u>，包括证书的域名、有效期等信息

- `certbot renew`: 续期证书

  它会自动检查证书是否快过期，如果快过期就会自动续期，否则会直接跳过（默认在证书到期前 30 天内续期，不需要手动操作）

- `certbot renew --cert-name example.com  --force-renewal --deploy-hook 'systemctl reload nginx'`: 强制续期指定证书

  用于测试续期证书是否正常，或者需要提前续期证书时使用

- `certbot renew --dry-run`: 模拟续期证书

  用于测试续期证书是否正常，不会实际续期证书，开启自动续期前可以先测试一下

- `certbot revoke --cert-name example.com`: 撤销证书

- `certbot delete --cert-name example.com`: 删除证书

  _也可以直接删除 `/etc/letsencrypt/live/example.com` 目录和 `/etc/letsencrypt/renewal/example.com.conf` 文件来实现_

#### 管理账号命令

- `certbot register`: 注册账号

- `certbot unregister`: 注销账号

- `certbot update_account`: 更新账号

- `certbot delete_account`: 删除账号

#### 可选参数

列出部分参数，更多参数请参考[官方文档](https://eff-certbot.readthedocs.io/en/latest/using.html#certbot-command-line-options)

- `--config-dir`: 指定配置目录，默认为 `/etc/letsencrypt/live`

  不推荐修改，不然之后的续期等操作也都要加上这个参数

- `--expand`: 允许扩展现有证书

  和标准的申请参数类似，但是它会添加新的域名到现有证书中

  如 `certbot certonly --expand -d example.com -d www.example.com` 可以将 `www.example.com` 添加到 `example.com` 的证书中

#### 常见错误

Certbot 会记录详细的错误信息，检查日志可以帮助排查问题，错误日志通常位于 `/var/log/letsencrypt/letsencrypt.log`。

- **some challenges have failed.**

  这个错误通常是由于 Let's Encrypt 无法访问到验证文件，可能是访问路径不对，或者是权限问题。

## SSH 连接

### SSH 基础

SSH 是一种加密的网络协议，用于在不安全的网络中安全地传输数据。

SSH 客户端可以通过 SSH 协议连接到远程服务器，进行远程登录、文件传输等操作。

#### SSH 相关目录

- `~/.ssh`: SSH 配置文件和密钥文件的默认存储目录。

- `~/.ssh/authorized_keys`: 存储远程服务器的公钥，用于 SSH 免密登录。

- `~/.ssh/config`: SSH 客户端的配置文件，用于配置 SSH 客户端的参数。

- `~/.ssh/know_hosts`: 存储已知的主机公钥，用于验证远程服务器的身份。

- `/etc/ssh/sshd_config`: SSH 服务的配置文件，用于配置 SSH 服务的参数。

- `/var/log/auth.log`: SSH 服务的日志文件。

#### SSH 常用命令

- `ssh username@remote_host`: 连接到远程服务器

- `ssh -Tv git@github.com`: 显示详细的连接过程，便于调试

- `ssh -p port username@remote_host`: 指定端口连接到远程服务器

- `ssh -i /path/to/private_key username@remote_host`: 使用指定的私钥连接到远程服务器

- `ssh-copy-id username@remote_host`: 将本地的公钥复制到远程服务器的 `authorized_keys` 文件中

### SSH 服务端配置

修改配置后需要重启 SSH 服务以使配置生效。

```bash
systemctl restart sshd
# ubuntu/debian
systemctl restart ssh
```

_不同的系统 ssh 服务名称可能不同，可以使用`systemctl list-unit-files --type=service | grep ssh`来查看_

#### 配置 SSH 登录方式

通过修改 `/etc/ssh/sshd_config` 文件来配置 SSH 服务，可以允许或禁止某些功能。

```bash
# 是否允许使用公钥进行身份验证，默认值为 `yes`
#PubkeyAuthentication yes

# 是否启用挑战响应身份验证，默认值为 `yes`，其实就是问答式认证，比如验证码或者动态口令（如 Google Authenticator）
#ChallengeResponseAuthentication yes
ChallengeResponseAuthentication no

# 是否允许 root 用户通过 SSH 登录,默认值为 `prohibit-password`，可以设置为 `yes` 或 `no`
PermitRootLogin yes
# 是否允许使用密码进行身份验证，默认值为 `yes`，可以设置为 `no` 来禁用密码登录
PasswordAuthentication no
```

还可以**为不同的用户设置不同的 SSH 配置项**，比如禁止某个用户使用密码登录，只允许使用公钥登录。

```bash
Match User username
    PasswordAuthentication no
    # 可以省略下面这行，因为默认就是允许使用公钥登录的
    PubkeyAuthentication yes
```

#### 设置用户允许访问的目录

可以通过 `ChrootDirectory` 指定用户登录后只能访问的目录。

```bash
# 可以创建一个不允许登录 Shell 的用户
sudo useradd -m ftpuser -s /usr/sbin/nologin
# 设置该用户的密码
sudo passwd ftpuser
# 把用户 home 指向目标目录
sudo usermod -d /www ftpuser
# 修改 sshd 配置文件  /etc/ssh/sshd_config
Match User ftpuser
    ChrootDirectory /www
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
# 记得重启 ssh 服务
systemctl restart sshd
```

#### 修改 SSH 端口

默认情况下，SSH 服务使用 22 端口，为了提高安全性，通过修改 `/etc/ssh/sshd_config` 文件可以修改 SSH 服务的端口。

```bash
# 修改配置文件
sudo vim /etc/ssh/sshd_config

# 找到以下行并修改端口号
# Port 22
Port 2222
```

**ssh.socket**

在有些系统中， `sshd` 不是直接由 `ssh.service` 启动的，而是通过 **`ssh.socket`** 来按需启动（这意味着 `sshd` 是 socket 激活的子进程）。

这个时候单独改 `sshd_config` 的 Port 是没有用的，还需要改 `ssh.socket` 的监听端口。

你可以用 `systemctl status ssh.socket` 查看该套接字状态，也可以看到该套接字位置。

正确修改端口方式（socket 模式）：

```bash
# 使用命令可以创建一个 override 文件，尽量避免直接改 socket 文件
sudo systemctl edit ssh.socket
    # 需要注意的是内容应该写在 ### Anything between here ... ### 下面

# 在打开的文件中输入以下内容（第一行 ListenStream= 是清空旧配置，第二行是新端口）
# 加入 ListenStream=0.0.0.0:22222 能够强行让服务器在 IPv4 网络下也开始监听该端口
[Socket]
ListenStream=
ListenStream=0.0.0.0:22222
ListenStream=[::]:22222
Accept=no
FreeBind=yes

# 重新加载 systemd 配置
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
sudo systemctl restart ssh.service
```

### SSH 客户端配置

SSH 配置文件通常位于 `~/.ssh/config`，如果不存在，可以手动创建。

#### 基础连接配置

通过修改 SSH 配置文件，可以为不同的主机配置不同的参数，避免每次都输入参数。

```bash
Host myserver
    HostName remote_host
    User username
    Port 22
    IdentityFile ~/.ssh/id_rsa
```

- `Host`: 指定主机别名，这意味着你可以使用别名来代替主机地址。

  （之后就可以使用`ssh myserver`来登录）

- `HostName`: 指定主机地址。

- `User`: 指定登录用户名。

- `Port`: 指定 SSH 端口。

- `IdentityFile`: 指定私钥文件(可选)。

  如果是密码登录，这一项可以省略，登录时会提示输入密码。需要注意的是，允许使用密码登录，需要服务端配置文件中 `PasswordAuthentication` 为 `yes`。

#### 更多配置项

- `logLevel`: 指定日志级别。(QUIET, FATAL, ERROR, INFO, VERBOSE, DEBUG, DEBUG1, DEBUG2, and DEBUG3)

- `Compression`: 指定压缩算法。

- `ForwardX11`: 指定是否启用 X11 转发。

- `ForwardX11Trusted`: 指定是否信任 X11 转发的客户端。

- `ForwardAgent`: 指定是否启用 SSH 代理转发。

### SSH 密钥生成及应用

如果想要通过 SSH 连接到远程服务器，可以使用 SSH 密钥来进行身份验证，而不是使用密码。

**生成 SSH 密钥**

```bash
ssh-keygen -t rsa -b 4096 -C "comment"
```

- `-t rsa`: 指定密钥类型为 RSA。

- `-b 4096`: 指定密钥长度为 4096 位。

- `-C "comment"`: 添加注释。

**将公钥复制到远程服务器**

```bash
ssh-copy-id username@remote_host
```

如果指定了端口或使用了非默认路径的私钥，可以添加参数：

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 22 username@remote_host
```

**手动复制公钥到远程服务器**

```bash
cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

复制到远程服务器后，可以通过以下命令测试是否成功，如果不需要输入密码即可登录，则表示成功。

```bash
ssh username@remote_host
```

**修改 SSH 密钥文件名称**

创建密钥对时，会询问是否使用默认名称，此时可以手动输入想要的名称，默认名称类似 `id_rsa` 和 `id_rsa.pub`。

_或者添加参数 `-f` 来指定文件路径及名称，如 `ssh-keygen -t rsa -b 4096 -C "comment" -f ~/.ssh/my_custom_key`_

如果创建钥匙对时，修改了文件名称，可能会导致部分服务如 `git` 无法使用，因为它们只会寻找默认名称文件如 `~/.ssh/id_rsa` 作为私钥。

如果需要使用自定义名称的私钥，可以在 `~/.ssh/config` 文件中添加以下内容（以 `gitee` 为例）：

```bash
Host gitee.com
  HostName gitee.com
  User git
  IdentityFile ~/.ssh/gitee_ed25519
```

## 防火墙

### ipset 和 iptables

iptables 是“规则执行器”，负责根据定义的规则对数据包进行匹配和处理。ipset 是“IP 地址数据库/集合”，负责高效地管理大量 IP 地址或网段。

ipset 本身并不会封 IP，它只是管理 IP 地址集合，真正的封禁动作需要通过 iptables 来实现。

#### 常见用法

```bash
# 创建一个可同时容纳 IPv4 地址和网段的黑名单集合，名字为 blocklist
sudo ipset create blocklist hash:net -exist

# 添加单个 IP 或网段
sudo ipset add blocklist 203.0.113.10 -exist
sudo ipset add blocklist 198.51.100.0/24 -exist

# 添加单个 IP 或网段，带有过期时间
sudo ipset add blocklist 203.0.113.10 timeout 86400 -exist
sudo ipset add blocklist 198.51.100.0/24 timeout 86400 -exist

# 将集合中的来源地址丢弃；-I 1 插入到 INPUT 链第一条
sudo iptables -I INPUT 1 -m set --match-set blocklist src -j DROP

# 查看规则命中数和集合成员
sudo iptables -L INPUT -n -v --line-numbers
sudo ipset list blocklist

# 删除整个集合
sudo ipset destroy blocklist

# 删除集合中的单个成员
sudo ipset del blocklist 203.0.113.10

# 根据规则编号删除，先用 iptables -L INPUT -n --line-numbers 确认编号
sudo iptables -D INPUT <规则编号>
```

- `-exist` 让集合或成员已经存在时不报错，便于脚本重复执行。

#### 案例：限制 SSH 仅允许办公网访问

将可信来源放入白名单，再明确拒绝其他来源访问 22 端口。规则必须以给出的顺序添加：先允许白名单，再拒绝其他 SSH 流量。

```bash
# 允许的 IP 和网段
sudo ipset create ssh_allowlist hash:net -exist
sudo ipset add ssh_allowlist 203.0.113.10 -exist
sudo ipset add ssh_allowlist 198.51.100.0/24 -exist

# 仅允许白名单访问 SSH；将端口替换为实际 SSH 端口
sudo iptables -I INPUT 1 -p tcp --dport 22 \
  -m set --match-set ssh_allowlist src -j ACCEPT
sudo iptables -I INPUT 2 -p tcp --dport 22 -j DROP
```

如果服务器已采用“默认拒绝入站”的策略，可只添加第一条 `ACCEPT` 规则，不必额外添加 SSH 的 `DROP` 规则。

#### 案例：临时封禁异常来源

`timeout` 由集合本身管理，到期后成员自动移除，不需要额外的定时任务。下面将来源临时封禁 1 小时：

```bash
# 创建支持超时的集合，默认超时 3600 秒
sudo ipset create temporary_blocklist hash:ip timeout 3600 -exist

# 单个成员也可以覆盖默认超时时间
sudo ipset add temporary_blocklist 203.0.113.10 timeout 600 -exist

# 仅在规则不存在时插入，避免重复执行脚本后生成相同规则
sudo iptables -C INPUT -m set --match-set temporary_blocklist src -j DROP 2>/dev/null || \
  sudo iptables -I INPUT 1 -m set --match-set temporary_blocklist src -j DROP

# 查看剩余超时时间
sudo ipset list temporary_blocklist
```

### 使用 ufw 管理防火墙

ufw 是 Ubuntu/Debian 系统中的一个简单的防火墙管理工具，可以用来配置 iptables 防火墙规则。

> 如果没有安装，可以使用`apt`来安装，命令为: `apt install ufw`

**基础命令**

- `ufw status verbose`: 查看当前防火墙状态

- `ufw status numbered`: 查看当前规则编号

- `ufw delete <编号>`: 有序号后就可以指定删除某条规则

  也可以直接使用 `ufw delete deny 8080/tcp` 来删除规则

- `ufw app list`: 查看服务列表

- `ufw reload`: 重新加载防火墙规则

**基础使用**

```bash
# 启用防火墙（开启后规则才生效）
sudo ufw enable

# 关闭防火墙（规则不再生效）
sudo ufw disable

# 设置默认策略：
# - 拒绝所有外部访问进入
# - 允许所有内部请求出去
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 允许 22 端口的 TCP 请求访问（常用于 SSH 登录）
sudo ufw allow 22/tcp

# 允许来自指定 IP 192.168.1.10 的主机访问本机 22 端口
sudo ufw allow from 192.168.1.10 to any port 22

# 拒绝指定端口（25/TCP），并附加说明
sudo ufw deny 25/tcp comment 'Block access to smtpd by default'

# 允许所有来源访问指定公网 IP 的 443 端口（HTTPS 服务）
sudo ufw allow from any to 74.86.26.69 port 443 proto tcp

# 允许子网 192.168.1.0/24 访问 Samba 服务（通过 UFW 应用配置）
sudo ufw allow from 192.168.1.0/24 to any app Samba

# 查看某个应用配置文件的信息（如 Squid 代理服务）
sudo ufw app info Squid
```

## 日期和时间

### 查看日期和时间

`cal` 命令用于显示日历，可以显示当前月份的日历，也可以显示指定月份的日历。

**cal 常用命令**

- `cal`: 显示当前月份的日历

  `-j` 显示儒略日历（Julian Calendar）

- `cal 2025`: 显示 2025 年的日历

- `cal 01 2025`: 显示 2025 年 01 月的日历

- `cal -3`: 显示上个月、当前月和下个月的日历

`date` 命令用于显示当前日期和时间，也可以用于设置系统时间。

**date 常用命令**

- `date`: 显示当前日期和时间

- `date "+%Y-%m-%d %H:%M:%S"`: 显示指定格式的日期和时间

- `date -s "2025-01-01 12:00:00"`: 设置系统时间

  `date -s "12:00:00"` 设置系统时间（只设置时间）

  `date -s "12:00"` 设置系统时间（只设置时间）

  `date -s "tomorrow"` 设置系统时间为明天

  `date -s "next year"` 设置系统时间为明年

  `date -s "last year"` 设置系统时间为去年

  `date -s "next month"` 设置系统时间为下个月

  `date -s "last month"` 设置系统时间为上个月

`hwclock` 命令用于显示硬件时钟的时间，也可以用于设置硬件时钟的时间。

**hwclock 常用命令**

- `hwclock`: 显示硬件时钟的时间

- `hwclock --systohc`: 将系统时间同步到硬件时钟

- `hwclock --hctosys`: 将硬件时钟同步到系统时间

### 设置服务器时区

不同地区的服务器时区不同，设置时区可以避免时间不一致的问题。

在 Linux 系统中，时区信息通常存储在 `/etc/localtime` 文件中。

`timedatectl` 命令用于显示和设置系统的时间和日期，也可以用于设置时区。

**timedatectl 常用命令**

- `timedatectl`: 显示当前时间和日期

- `timedatectl set-timezone Asia/Shanghai`: 设置时区为上海

- `timedatectl set-time "2025-01-01 12:00:00"`: 设置系统时间

- `timedatectl set-ntp true`: 启用 NTP 时间同步

  `timedatectl set-ntp false` 禁用 NTP 时间同步

**注意**: 设置时区后，MySQL 等服务不一定会自动更新时区，需要重启服务才能生效。

## GNU gettext 多语言

`gettext` 是 GNU 软件包中的一个工具集，用于处理多语言支持。它包括 `gettext`、`msgfmt`、`msgmerge`、`msginit`、`msgunfmt`、`ngettext`、`xgettext` 等命令。

### 多语言文件及与语法

多语言文件通常以 `.po` 和 `.mo` 为后缀名，`.po` 文件是可读的文本文件，包含了原始字符串和翻译后的字符串，而 `.mo` 文件是编译后的二进制文件，供程序使用。

`.pot` 文件是模板文件，包含了所有需要翻译的字符串，可以用来生成 `.po` 文件。

它的基础语法格式如下：

```bash
# 原始文本及翻译文本
msgid "Original string"
msgstr "Translated string"
# 带有上下文的翻译
msgctxt "Context"
msgid "Original string"
msgstr "Translated string"
# 带有复数形式的翻译
msgid "Singular string"
msgid_plural "Plural string"
msgstr[0] "Translated singular string"
msgstr[1] "Translated plural string"
```

元数据字段，通常出现在 `.po` 文件的开头，用于描述翻译文件的信息：

```bash
msgid ""
msgstr ""
"Project-Id-Version: PACKAGE VERSION\n"
"POT-Creation-Date: 2024-06-01 12:00+
" "Language-Team: LANGUAGE <
" "MIME-Version: 1.0\n"
" "Content-Type: text/plain; charset=UTF-8\n"
" "Content-Transfer-Encoding: 8bit\n"
" "Plural-Forms: nplurals=2; plural=(n != 1);\n"
```

另外还有一些常用的特殊字段：

- `#`： 翻译说明，普通注释

- `#.`: 翻译注释

- `#: `: 代码位置注释

- `#, `: 标志注释

- `#~ `: 已删除的翻译条目（标识和翻译文本需要成对出现，不然会报错）

### 常用工具

```bash
# 从源码中提取需要翻译的字符串
xgettext -o messages.pot *.c
# 基于 .pot 创建某种语言的 .po 文件
msginit -l zh_CN -i messages.pot
# 当源码更新后，同步旧翻译
msgmerge zh_CN.po messages.pot
# 重新编译成机器可读格式
msgfmt zh_CN.po -o zh_CN.mo
# 反编译成可读文本
msgunfmt zh_CN.mo -o zh_CN.po
```

### 实用案例

#### wordpress 多语言提取

```bash
xgettext \
  --language=PHP \
  --from-code=UTF-8 \
  --keyword=__ \
  --keyword=_e \
  --keyword=_x:1,2c \
  --keyword=_ex:1,2c \
  --keyword=_n:1,2 \
  --keyword=_nx:1,2,4c \
  -o messages.pot \
  $(find . -name "*.php")
```

## Apache HTTPD 工具集

`apache2-utils` 是一个包含 Apache HTTPD 服务器工具的软件包，其中包含了一些用于管理 Apache HTTPD 服务器的命令行工具。

### htpasswd

`htpasswd` 是一个用于创建和管理存储用户名和加密密码文件的工具。

- `htpasswd -c /etc/nginx/.htpasswd username`: 创建一个新文件并添加用户

- `htpasswd /etc/nginx/.htpasswd username`: 添加一个新的用户

- `htpasswd -cs /etc/nginx/.htpasswd username`: 创建一个新文件并添加用户（使用 SHA 加密）

## 第三方工具

### 网络监控

#### iftop

`iftop` 是一个实时的网络流量监控工具，可以用来查看网络流量的来源和目的地。

**常用的命令:**

- `iftop -i eth0` 可以监控指定网卡的流量

- `iftop -i eth0 -f "host 192.168.1.1"` 可以监控指定主机的流量

#### tcpdump

`tcpdump` 是一个网络抓包工具，可以用来捕获网络数据包并进行分析。

macOS 下可以直接使用 `tcpdump` 命令，Linux 下可以使用 `apt` 安装。

**常用的命令:**

- `tcpdump -i eth0`: 可以监控指定网卡的流量
  - `-i` 参数表示指定网卡

- `tcpdump -i eth0 -n`: 可以显示 IP 地址而不是域名

- `tcpdump -i eth0 -c 10`: 可以捕获指定数量的数据包

- `tcpdump -i eth0 -w output.pcap`: 可以将捕获的数据包保存到文件

- `tcpdump -i eth0 -r input.pcap`: 可以读取保存的数据包文件

- `tcpdump -i lo0 -X 'tcp port 8080'`: 可以查看指定端口的数据包
  - `lo0` 表示本地回环接口（它只在主机内部进行通信而不通过物理网络硬件）

    这个标识在不同系统上可能不同，Linux 下一般是`lo`，macOS 下是`lo0`

  - `-X` 参数表示以十六进制显示数据包内容（不加这个参数只显示头部信息）

**本地模拟测试**

我们首先可以用 python 来模拟一个简单的 HTTP 服务器:

```python
python -m http.server 8080
```

然后使用`tcpdump`来查看数据包:

```bash
tcpdump -i lo0 -X 'tcp port 8080'
```

最后用 `curl http://localhost:8080` 来访问这个服务器，就可以看到数据包的内容了。

### 终端工具

#### tmux

`tmux` 是一个终端复用工具，可以在一个终端窗口中创建多个会话，每个会话可以包含多个窗格。

- `tmux new -s session_name`: 创建一个新的会话

- `tmux attach -t session_name`: 连接到一个会话

- `tmux ls`: 列出所有会话

- `tmux kill-session -t session_name`: 关闭一个会话

### 进程服务管理

#### supervisor

`supervisor` 是一个进程管理工具，可以用来管理系统中的各种进程。

- `supervisord`: 启动 supervisor

- `supervisorctl`: 进入 supervisor 控制台

- `supervisorctl status`: 查看所有进程状态

- `supervisorctl start process_name`: 启动一个进程

- `supervisorctl stop process_name`: 停止一个进程

- `supervisorctl restart process_name`: 重启一个进程

- `supervisorctl reread`: 重新读取配置文件

- `supervisorctl update`: 更新配置文件
