# Linux 学习资料库 V1.0

> 面向 Ubuntu / WSL2、Bash、Python 工程开发及机器人软件开发。更新日期：2026-12-15。
> 本文既是学习教材目录，也是日常命令速查手册。未来章节是预习资料，不代表已经完成学习或验收。

## 0. 使用方法与记忆标识

| 标识 | 记忆要求 | 验收标准 |
|---|---|---|
| 🔴 A · 必记 | 高频命令、核心概念和安全规则 | 不查资料能写出常用命令、解释作用 |
| 🟠 B · 必懂 | 理解原理和应用场景 | 能判断何时使用，语法可查阅 |
| 🔵 C · 会查 | 低频选项、配置和管理操作 | 知道关键词，能查手册并安全使用 |
| ⚪ D · 了解 | 进阶技术或当前阶段非重点 | 知道用途，不要求背诵或操作 |

学习状态：✅ 已讲解（尚未统一上机验收）；⏳ 待系统学习（可预习）；★ 重要安全规则。

**记忆顺序：先学已讲解章节的 A，再理解 B；C/D 不进行机械默写。未来章节在正式学习后再纳入背诵。** 每次复习尝试先回忆命令用途，再看例子，最后在专用测试目录中使用。不要直接复制删除、权限修改或系统管理命令到真实项目。

## 目录与课程路线

| 章节 | 内容 | 状态 |
|---|---|---|
| P01-01 | Linux 内核、发行版 | ✅ |
| P01-02 | WSL2、Ubuntu、开发环境 | ✅ |
| P01-03 | 文件系统与路径 | ✅ |
| P01-04 | 基础操作命令 | ✅ |
| P01-05 | 用户、权限与所有权 | ✅ |
| P01-06 | APT 软件包管理 | ✅ |
| P01-07 | Bash、环境变量、PATH、命令查找 | ⏳ |
| P01-08 | 标准流、重定向、管道与命令组合 | ⏳ |
| P01-09 | 进程与任务控制 | ⏳ |
| P01-10 | Bash 脚本编程 | ⏳ |
| P01-11 | Linux Python 工程、Git、VS Code | ⏳ |
| P02-01 | 系统资源、磁盘、挂载与归档 | ⏳ |
| P02-02 | 网络、SSH、远程传输 | ⏳ |
| P02-03 | 服务、日志、定时任务 | ⏳ |
| P02-04 | 设备、内核接口与机器人开发基础 | ⏳ |
| P02-05 | 编译工具链、CMake 与工程排障 | ⏳ |
| P02-06 | 综合实践、常用命令复习 | ⏳ |

---

# 第一部分：已经讲解的知识

## 1. Linux 基础认知（P01-01）✅

| 知识 | 说明 | 要求 |
|---|---|---|
| Linux 内核 | 管理 CPU、内存、进程、设备和系统资源 | 🔴 A |
| Linux 发行版 | 内核加系统工具、软件包管理等组成的系统 | 🔴 A |
| Ubuntu | 本课程主环境；适合开发与科研 | 🔴 A |
| Debian | Ubuntu 的基础发行版，重视稳定性 | ⚪ D |
| Fedora / Arch | 其他发行版，有各自的软件管理与维护方式 | ⚪ D |
| Terminal | 输入和显示命令的界面 | 🔴 A |
| Shell | 解释命令、调用程序并支持脚本 | 🔴 A |
| Bash | 常用 Shell，也是一种脚本语言 | 🔴 A |

关系：终端 → Shell → 应用程序/系统调用 → 内核 → 硬件。Shell 并不是所有应用程序访问内核的必经环节。

## 2. Windows 与 Linux 环境（P01-02）✅

| 环境 | 本质 | 要求 |
|---|---|---|
| WSL2 | Windows 中借助轻量虚拟机运行真实 Linux 内核 | 🔴 A |
| WSL1 | 通过兼容层转换系统调用，不使用独立 Linux 内核 | 🟠 B |
| MSYS2 UCRT64 | Windows 原生开发与类 Unix 工具环境，不等于 Linux | 🔴 A |
| Git Bash | Git for Windows 提供的 Bash 环境 | 🟠 B |
| 虚拟机 / 双系统 | 完整虚拟系统 / 独立安装另一操作系统 | 🟠 B |

Windows 和 WSL 的 Python、Git、SSH 配置和虚拟环境可能不同。不能把 Windows 的 `.venv` 直接当作 Linux 的虚拟环境使用。

以下 WSL 管理命令是后续实操预习（在 Windows PowerShell 执行）：

| 命令 | 作用 | 要求 |
|---|---|---|
| `wsl -l -v` | 列出发行版及 WSL 版本 | 🔴 A（待实操） |
| `wsl --status` | 查看 WSL 状态 | 🔵 C |
| `wsl --list --online` | 列出可安装发行版 | 🔵 C |
| `wsl --install -d Ubuntu` | 安装 Ubuntu（需满足系统条件） | 🔵 C |
| `wsl -d Ubuntu` | 启动指定发行版 | 🟠 B |
| `wsl --shutdown` | 停止全部 WSL 实例，先保存工作 | 🔵 C |

★ 不随意使用 `wsl --unregister`：它会删除对应发行版及其数据。

## 3. 文件系统与路径（P01-03）✅

| 路径 | 说明 | 要求 |
|---|---|---|
| `/` | 整个 Linux 文件系统的根目录 | 🔴 A |
| `/home` | 普通用户主目录通常所在位置 | 🔴 A |
| `~` | 当前用户主目录（由 Shell 展开） | 🔴 A |
| `/root` | root 用户通常的主目录 | 🟠 B |
| `/etc` | 系统级配置 | 🟠 B |
| `/usr` | 软件及系统资源 | 🟠 B |
| `/bin`、`/sbin` | 常用程序、系统管理程序（现代系统常链接至 /usr） | 🟠 B |
| `/var`、`/var/log` | 经常变化的数据、日志 | 🟠 B |
| `/tmp` | 临时文件 | 🟠 B |
| `/mnt` | 常见挂载位置；WSL 默认 Windows 盘符挂载于此 | 🔴 A |
| `/dev` | 设备文件 | 🟠 B |
| `/proc`、`/sys` | 内核提供的虚拟文件系统接口 | 🟠 B |
| `/opt` | 可选附加软件 | ⚪ D |
| `/run` | 运行时状态数据 | ⚪ D |

- 🔴 A：绝对路径以 `/` 开头；相对路径基于当前目录；`.` 当前目录，`..` 父目录。
- 🔴 A：Linux 文件名通常区分大小写；隐藏文件一般以点开头。
- 🔴 A：路径有空格时使用引号，如 `cd "My Project"`。

| 环境 | 同一 Windows E 盘目录的路径表示 |
|---|---|
| Windows | `E:\编程\学习日志` |
| MSYS2（默认） | `/e/编程/学习日志` |
| WSL（默认） | `/mnt/e/编程/学习日志` |

Linux 工程优先保存在 WSL 的 `~/projects/`，尤其涉及大量小文件、Linux 权限或编译时。

## 4. 基础操作命令（P01-04）✅

命令通式：`command [options] [arguments]`。方括号表示可选部分，不需要输入。短选项有时可以合并，如 `ls -la`。

### 4.1 目录浏览与创建

| 命令 | 作用 | 要求 |
|---|---|---|
| `pwd` | 查看当前目录 | 🔴 A |
| `ls` | 列出目录内容 | 🔴 A |
| `ls -l` | 显示详情 | 🔴 A |
| `ls -a` | 显示隐藏条目 | 🔴 A |
| `ls -lh` | 详情与易读大小 | 🔴 A |
| `ls -lah` | 组合上述常用选项 | 🔴 A |
| `ls -R` | 递归列出子目录 | 🔵 C |
| `cd path` | 切换目录 | 🔴 A |
| `cd ..` / `cd ~` / `cd /` | 父目录 / 主目录 / 根目录 | 🔴 A |
| `cd -` | 返回上次所在目录 | 🟠 B |
| `mkdir project` | 创建目录 | 🔴 A |
| `mkdir -p project/src` | 创建缺少的父目录 | 🔴 A |
| `touch main.py` | 创建空文件；存在时默认更新时间戳 | 🔴 A |

### 4.2 复制、移动与删除

| 命令 | 作用 | 要求 |
|---|---|---|
| `cp a.txt b.txt` | 复制文件 | 🔴 A |
| `cp -r src/ backup/` | 递归复制目录 | 🔴 A |
| `cp -i a.txt b.txt` | 覆盖前询问 | 🟠 B |
| `mv a.txt b.txt` | 移动或重命名 | 🔴 A |
| `mv -i a.txt target/` | 覆盖前询问 | 🟠 B |
| `rm a.txt` | 删除文件 | 🔴 A |
| `rm -i a.txt` | 删除前确认 | 🔴 A |
| `rm -r test_dir/` | 递归删除 | 🔴 A |
| `rm -ri test_dir/` | 递归删除并交互确认 | 🔴 A |
| `rm -rf test_dir/` | 递归强制删除；仅理解风险 | 🟠 B ★ |

★ `rm` 通常不经过回收站；`cp` 和 `mv` 也可能覆盖目标。先用 `pwd`、`ls` 确认路径。上述目录仅为示例，不要在真实资料目录照抄删除操作。

### 4.3 查看内容与日志

| 命令 | 作用 | 要求 |
|---|---|---|
| `cat README.md` | 输出整个文件 | 🔴 A |
| `less README.md` | 分页查看，`q` 退出 | 🔴 A |
| `head -n 20 main.py` | 查看前20行 | 🟠 B |
| `tail -n 20 app.log` | 查看后20行 | 🟠 B |
| `tail -f app.log` | 持续跟踪追加内容，Ctrl+C 停止 | 🔴 A |
| `wc -l main.py` | 统计换行符数量（通常视为行数） | 🟠 B |
| `wc -w file.txt` / `wc -c file.txt` | 统计单词 / 字节 | 🔵 C |

### 4.4 搜索

| 命令 | 作用 | 要求 |
|---|---|---|
| `find . -name "*.py"` | 递归按名称查找 | 🔴 A |
| `find . -type f -name "*.py"` | 只查普通文件 | 🟠 B |
| `find . -type d -name tests` | 查找目录 | 🟠 B |
| `find . -iname "*.jpg"` | 忽略大小写查找 | 🔵 C |
| `grep "ERROR" app.log` | 查找匹配内容的行 | 🔴 A |
| `grep -n "ERROR" app.log` | 显示行号 | 🟠 B |
| `grep -rn "import pathlib" src/` | 递归搜索内容并显示行号 | 🔴 A |
| `grep -i "error" app.log` | 忽略大小写 | 🟠 B |
| `grep -v "DEBUG" app.log` | 输出不匹配的行 | 🔵 C |

🔴 A：find 找文件路径，grep 找文件内容；`find` 的通配表达式通常用引号保护，避免 Bash 提前展开。

### 4.5 Python 对照

| Linux | Python（功能近似） |
|---|---|
| pwd / ls / cd | `Path.cwd()` / `Path.iterdir()` / `os.chdir()` |
| mkdir / touch | `Path.mkdir()` / `Path.touch()` |
| cp / cp -r / mv | `shutil.copy()` / `shutil.copytree()` / `shutil.move()` |
| rm / rm -r | `Path.unlink()` / `shutil.rmtree()` |
| cat / find | `Path.read_text()` / `Path.rglob()` |

## 5. 用户与权限（P01-05）✅

### 5.1 用户与提权

| 命令/概念 | 作用 | 要求 |
|---|---|---|
| root | 超级用户，拥有很高权限 | 🔴 A |
| User / Group | 用户 / 用户组 | 🔴 A |
| `whoami` | 当前有效用户名 | 🔴 A |
| `id` | 用户 ID、组 ID、所属组 | 🟠 B |
| `groups` | 所属用户组 | 🟠 B |
| `sudo command` | 按授权策略以其他身份执行，默认通常为 root | 🔴 A |

★ 不要遇到 Permission denied 就无条件 sudo；先检查所有权、权限及目标路径。

### 5.2 权限读取与计算

`-rwxr-xr--`：第一个 `-` 是普通文件；之后依次为所有者、所属组、其他用户的权限。`d` 表示目录，`l` 表示符号链接。

| 字符 | 数值 | 文件 | 目录 |
|---|---:|---|---|
| r | 4 | 读取内容 | 列出条目名称 |
| w | 2 | 修改内容 | 修改目录条目（通常还需 x） |
| x | 1 | 执行 | 穿过目录、访问已知名称 |
| - | 0 | 无该权限 | 无该权限 |

🔴 A：每组权限数值相加，如 `rwx=7`、`rw-=6`、`r-x=5`、`r--=4`。删除文件通常由父目录权限决定，并可能受 sticky bit 等额外规则限制。

| 数字 | 权限 | 常见用途 | 要求 |
|---|---|---|---|
| 644 | rw-r--r-- | 普通文件 | 🔴 A |
| 755 | rwxr-xr-x | 可执行脚本、目录 | 🔴 A |
| 600 | rw------- | 私钥、敏感配置 | 🔴 A |
| 700 | rwx------ | 私人目录或脚本 | 🔴 A |
| 777 | rwxrwxrwx | 全部权限；一般不要使用 | 🔴 A ★ |

### 5.3 修改权限与所有权

| 命令 | 作用 | 要求 |
|---|---|---|
| `chmod u+x run.sh` | 给所有者增加执行权限 | 🔴 A |
| `chmod o-w config.ini` | 移除其他用户写权限 | 🟠 B |
| `chmod a+r README.md` | 给所有类别增加读取权限 | 🟠 B |
| `chmod 755 run.sh` | 设置指定数字权限 | 🔴 A |
| `chmod 600 ~/.ssh/id_rsa` | 限制已有私钥权限 | 🟠 B |
| `chmod 700 ~/.ssh` | 限制 SSH 目录权限 | 🟠 B |
| `sudo chown student main.py` | 修改所有者（示例用户） | 🔵 C |
| `sudo chown student:developers main.py` | 修改所有者与组 | 🔵 C |
| `sudo chgrp developers main.py` | 修改所属组 | 🔵 C |

`u/g/o/a` 代表所有者/组/其他/全部，`+/-/=` 代表增加/移除/设置。★ 不随意递归修改系统目录权限；WSL 的 Windows 挂载目录权限行为受挂载选项和 Windows ACL 影响。

## 6. Ubuntu 软件包管理（P01-06）✅

| 命令 | 作用 | 要求 |
|---|---|---|
| `sudo apt update` | 刷新软件包索引，不升级软件 | 🔴 A |
| `sudo apt upgrade` | 升级可升级的软件包 | 🔴 A |
| `sudo apt install git` | 安装系统软件包 | 🔴 A |
| `sudo apt remove git` | 卸载软件，通常保留受管理的配置 | 🟠 B |
| `sudo apt purge git` | 卸载并移除包管理的配置 | 🔵 C |
| `apt search cmake` | 搜索软件包 | 🟠 B |
| `apt show cmake` | 查看软件包信息 | 🔵 C |
| `apt list --installed` | 列出已安装软件包 | 🔵 C |
| `sudo apt autoremove` | 清理不再需要的自动依赖 | 🔵 C ★ |

🔴 A：APT 管系统软件；venv 隔离项目 Python 环境；pip 管 Python 软件包。

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip git
mkdir -p ~/projects/demo
cd ~/projects/demo
python3 -m venv .venv
source .venv/bin/activate
python -m pip install rich
```

以上为示例流程。Ubuntu 的 Python 版本由发行版决定，不保证是 3.13。★ 避免 `sudo pip install`；系统 Python 可能由发行版管理，应优先使用虚拟环境。升级、卸载和自动清理前阅读 APT 的变更清单。

---

# 第二部分：后续计划学习的知识（预习库）

> 下列 A/B/C/D 是未来正式学习后的建议记忆等级，目前不要求背诵。这里的章节划分是为工程开发目标制定的建议路线，后续可调整。

## 7. Bash、环境变量与命令查找（P01-07）⏳

| 知识/命令 | 作用 | 要求 |
|---|---|---|
| `name="Python"` | 设置 Shell 变量，等号两边不加空格 | 🔴 A |
| `echo "$name"` | 展开并输出变量 | 🔴 A |
| `export APP_ENV=dev` | 将变量导出给后续子进程 | 🔴 A |
| `printenv PATH` | 显示环境变量 | 🟠 B |
| `echo "$PATH"` | 查看命令搜索路径 | 🔴 A |
| `export PATH="$HOME/.local/bin:$PATH"` | 为当前 Shell 增加搜索目录 | 🟠 B |
| `unset APP_ENV` | 取消变量 | 🟠 B |
| `command -v python3` | 查找命令解析结果 | 🔴 A |
| `type git` / `type -a git` | 判断命令类型 / 列出匹配 | 🟠 B |
| `which python3` | 查找 PATH 中外部程序，行为依实现而异 | 🟠 B |
| `man ls` / `ls --help` | 查阅手册或帮助 | 🔴 A |
| `help cd` | 查看 Bash 内置命令帮助 | 🟠 B |
| `history` | 查看命令历史 | 🟠 B |
| `alias ll='ls -lah'` | 创建命令别名 | 🔵 C |
| `source ~/.bashrc` | 在当前 Shell 执行配置文件 | 🟠 B |

PATH 是由冒号分隔的目录列表。Bash 还会处理别名、函数和内置命令，不只是搜索 PATH。当前 Shell 设置的普通变量并不自动传给子进程。

常见配置：`~/.bashrc`（交互式非登录 Bash）、`~/.profile` 或 `~/.bash_profile`（登录 Shell，读取规则不同）。修改前备份，不要盲目覆盖 PATH，也不要把密钥直接写入命令历史。

引号：单引号通常禁止变量展开，双引号允许变量展开并保留空格，反斜杠可以转义字符。通配符 `*`、`?`、`[abc]` 由 Shell 展开（与正则表达式不同）。

## 8. 标准流、管道与组合（P01-08）⏳

| 符号/命令 | 作用 | 要求 |
|---|---|---|
| stdin / stdout / stderr | 标准输入0、标准输出1、标准错误2 | 🔴 A |
| `echo hello > out.txt` | 输出到文件，覆盖原内容 | 🔴 A ★ |
| `echo hello >> out.txt` | 追加输出 | 🔴 A |
| `sort < data.txt` | 从文件读取标准输入 | 🟠 B |
| `python app.py 2> error.log` | 错误输出重定向 | 🔴 A |
| `python app.py > all.log 2>&1` | 将标准输出和错误写入同一文件 | 🟠 B |
| `ls -la \| less` | 将前一个命令的标准输出传给后一个 | 🔴 A |
| `grep ERROR app.log \| wc -l` | 统计匹配 ERROR 的行数 | 🔴 A |
| `python app.py \| tee run.log` | 同时显示并写入标准输出 | 🟠 B |
| `cmd1 && cmd2` | 前者成功才执行后者 | 🔴 A |
| `cmd1 \|\| cmd2` | 前者失败才执行后者 | 🔴 A |
| `cmd1; cmd2` | 顺序执行，不依赖前者成功 | 🔴 A |
| `echo $?` | 查看上一条命令/管道的退出状态 | 🔴 A |
| `set -o pipefail` | 管道中任一命令失败时使管道状态反映失败 | 🟠 B |
| `sort data.txt \| uniq -c` | 排序后统计相邻相同行 | 🟠 B |
| `cut -d ',' -f 1 data.csv` | 简单分隔文本取第一字段（非完整 CSV 解析器） | 🔵 C |
| `awk` / `sed` / `xargs` | 字段处理、流编辑、参数构造 | 🔵 C |

★ `>` 可能在命令执行前就截断目标文件；不要用同一文件作为输入和覆盖输出。管道默认只传标准输出。退出状态 0 通常表示成功，非 0 含义由命令定义。

## 9. 进程与任务控制（P01-09）⏳

| 命令/操作 | 作用 | 要求 |
|---|---|---|
| PID | 进程标识符 | 🔴 A |
| `ps` / `ps aux` | 查看进程 / 常见全局进程列表 | 🔴 A |
| `pgrep -a python` | 按名称查找进程 | 🟠 B |
| `top` | 实时观察进程和资源，q 退出 | 🔴 A |
| `kill PID` | 默认发送 SIGTERM，请求终止 | 🔴 A |
| `kill -9 PID` | SIGKILL 强制终止，无法正常清理 | 🟠 B ★ |
| `Ctrl+C` | 通常向前台任务发送 SIGINT | 🔴 A |
| `Ctrl+Z` | 通常暂停前台任务 | 🟠 B |
| `command &` | 后台启动 | 🔴 A |
| `jobs` | 查看当前 Shell 的任务 | 🟠 B |
| `fg %1` / `bg %1` | 将任务切到前台 / 后台继续 | 🟠 B |
| `wait` | 等待当前 Shell 子任务 | 🔵 C |
| `nohup command > run.log 2>&1 &` | 避免常见挂断信号影响，不保证服务永久运行 | 🔵 C |
| `tmux` | 终端会话管理 | 🔵 C |

PID 和 jobs 编号不是同一种编号。★ 终止前确认进程归属，优先正常停止；不要直接强杀系统或机器人控制服务。后台运行不等于进程托管，长期服务后续使用 systemd 等工具。

## 10. Bash 脚本（P01-10）⏳

### 10.1 必须理解的基础

| 写法 | 作用 | 要求 |
|---|---|---|
| `#!/usr/bin/env bash` | 指明直接执行脚本时使用 Bash | 🟠 B |
| `bash demo.sh` | 使用 Bash 读取并运行脚本 | 🔴 A |
| `chmod u+x demo.sh` 后 `./demo.sh` | 赋执行权限后直接执行 | 🔴 A |
| `$1`、`$2` | 位置参数 | 🔴 A |
| `"$@"` | 保留各个位置参数的边界 | 🟠 B |
| `$#` | 参数数量 | 🟠 B |
| `$(pwd)` | 命令替换 | 🔴 A |
| `read -r value` | 读取用户输入 | 🟠 B |
| `exit 1` | 以失败状态退出 | 🔴 A |
| `[[ -d "$path" ]]` | 判断是否为目录 | 🟠 B |
| `[[ -f "$path" ]]` | 判断是否为普通文件 | 🟠 B |
| `[[ -z "$value" ]]` | 判断字符串为空 | 🟠 B |
| `(( n + 1 ))` / `$((n+1))` | 算术求值 / 算术展开 | 🟠 B |
| `set -u` / `set -e` / `set -o pipefail` | 未定义变量、错误退出、管道状态控制；有例外 | 🔵 C |
| `trap` | 处理信号或退出时清理 | 🔵 C |

### 10.2 示例：条件、循环、函数

```bash
#!/usr/bin/env bash

project="${1:-.}"
if [[ ! -d "$project" ]]; then
    echo "Not a directory: $project" >&2
    exit 1
fi

for name in Python Git Bash; do
    echo "$name"
done

show_path() {
    printf 'Project: %s\n' "$1"
}
show_path "$project"
```

🔴 A：理解 `if ...; then ... fi`、`for ...; do ... done` 的结构，能写简单脚本。🟠 B：`while`、`case`、函数局部变量、数组、参数默认值与错误检查。

脚本应使用 LF 换行、对路径变量加双引号、检查关键命令的退出状态。`set -e` 并非万能错误处理，尤其在条件判断、管道等场景存在例外。复杂数据处理优先使用 Python，不必全部用 Bash 实现。

## 11. Linux Python、Git 与 VS Code 开发（P01-11）⏳

| 命令 | 作用 | 要求 |
|---|---|---|
| `python3 --version` | 查看系统 Python 版本 | 🔴 A |
| `python3 -m venv .venv` | 创建 Linux 虚拟环境 | 🔴 A |
| `source .venv/bin/activate` | 激活虚拟环境 | 🔴 A |
| `deactivate` | 退出虚拟环境 | 🔴 A |
| `python -m pip install -r requirements.txt` | 安装依赖 | 🔴 A |
| `python -m pip install -e .` | 开发模式安装项目 | 🔴 A |
| `python -m pip check` | 检查已安装依赖一致性 | 🟠 B |
| `python -m build` | 构建 wheel/sdist（需先安装 build） | 🟠 B |
| `python -c 'import sys; print(sys.executable)'` | 检查实际 Python 路径 | 🟠 B |
| `git status/add/commit/push/pull` | 日常版本管理，沿用已学 Git 知识 | 🔴 A |
| `code .` | 从 WSL 项目目录打开 VS Code（需配置 WSL 集成） | 🟠 B |

WSL 工程实践：在 Linux 文件系统中新建项目 → 使用 VS Code WSL 扩展连接 → 选择 Linux `.venv` 解释器 → 安装依赖 → 运行测试 → Git 管理。若 SSH 尚未配置，应在对应环境重新检查密钥路径和权限，不能默认 Windows 配置已经共享。

## 12. 系统资源、磁盘与归档（P02-01）⏳

| 命令 | 作用 | 要求 |
|---|---|---|
| `uname -a` | 查看内核及系统架构信息 | 🟠 B |
| `cat /etc/os-release` | 查看发行版 | 🔴 A |
| `free -h` | 查看内存与交换空间 | 🔴 A |
| `df -h` | 查看各文件系统容量和剩余空间 | 🔴 A |
| `du -sh project/` | 查看目录占用空间 | 🔴 A |
| `lsblk` | 查看块设备结构 | 🟠 B |
| `lscpu` / `nproc` | 查看 CPU 信息 / 可用处理器数量 | 🟠 B |
| `uptime` | 运行时长及负载 | 🟠 B |
| `stat file.txt` | 查看文件元数据 | 🔵 C |
| `file unknown` | 根据特征识别文件类型 | 🟠 B |
| `ln -s target shortcut` | 创建符号链接 | 🟠 B |
| `findmnt` | 查看文件系统挂载关系 | 🔵 C |
| `mount` / `umount` | 挂载 / 卸载文件系统 | 🔵 C ★ |
| `tar -czf backup.tar.gz project/` | 创建 gzip 压缩归档 | 🟠 B |
| `tar -tzf backup.tar.gz` | 查看归档成员 | 🟠 B |
| `tar -xzf backup.tar.gz -C restore/` | 解压到已存在的目标目录 | 🟠 B |
| `unzip archive.zip` | 解压 ZIP（需安装 unzip） | 🔵 C |

理解：`df` 查看文件系统空间，`du` 统计指定路径占用；符号链接类似路径引用，硬链接是同一 inode 的额外名称。★ 归档来自不可信来源时先检查内容，在隔离目录解压；不要随意格式化、挂载写入或卸载系统磁盘。

## 13. 网络、SSH、远程传输（P02-02）⏳

| 命令 | 作用 | 要求 |
|---|---|---|
| `ip addr` | 查看网络接口与地址 | 🔴 A |
| `ip route` | 查看路由 | 🟠 B |
| `ping -c 4 example.com` | 测试 ICMP 连通性（失败不一定代表服务不可用） | 🔴 A |
| `curl -I https://example.com` | 请求 HTTP 响应头 | 🟠 B |
| `curl -o page.html https://example.com` | 将响应保存到文件 | 🟠 B |
| `ss -lnt` / `ss -lntu` | 查看监听 TCP / TCP+UDP 套接字 | 🟠 B |
| `getent hosts example.com` | 检查系统主机名解析 | 🔵 C |
| `ssh user@host` | 登录获授权的远程主机 | 🔴 A |
| `ssh -p 2222 user@host` | 指定 SSH 端口 | 🟠 B |
| `ssh -i ~/.ssh/id_ed25519 user@host` | 指定身份文件 | 🟠 B |
| `scp file.txt user@host:~/` | 向远程主机复制文件 | 🟠 B |
| `scp user@host:~/file.txt ./` | 下载远程文件 | 🟠 B |
| `rsync -av --dry-run src/ user@host:~/dest/` | 预览同步方案（需安装 rsync） | 🔵 C |
| `ssh-keygen` / `ssh-add` | 密钥生成与 Agent 管理 | 🔵 C |

核心概念：IP、端口、DNS、TCP/UDP、客户端/服务端、SSH 加密与认证。SSH 公钥可上传，私钥不得公开。首次连接应通过可信渠道核对服务器主机指纹，不应习惯性忽略主机密钥变化。WSL 网络、USB 和 Windows 防火墙配置后续按实际环境处理。

## 14. 服务、日志与定时任务（P02-03）⏳

| 命令 | 作用 | 要求 |
|---|---|---|
| `systemctl status example.service` | 查看服务状态（示例服务名） | 🔴 A |
| `sudo systemctl start example.service` | 启动服务 | 🟠 B |
| `sudo systemctl stop example.service` | 停止服务 | 🟠 B |
| `sudo systemctl restart example.service` | 重启服务 | 🟠 B |
| `sudo systemctl enable example.service` | 配置服务开机启动，不一定立即启动 | 🟠 B |
| `sudo systemctl daemon-reload` | 重新读取 unit 配置 | 🔵 C |
| `journalctl -u example.service -n 50` | 查看服务最近50条日志 | 🔴 A |
| `journalctl -u example.service -f` | 实时查看服务日志 | 🔴 A |
| `journalctl -b` | 查看本次启动日志 | 🟠 B |
| `crontab -l` / `crontab -e` | 查看 / 编辑用户定时任务 | 🔵 C |
| systemd timer | systemd 管理的定时执行机制 | ⚪ D |

systemd 是常见的 Linux 初始化与服务管理系统；WSL 需确认当前发行版启用且运行 systemd。服务配置文件一般包含 `[Unit]`、`[Service]`、`[Install]`，涉及用户身份、工作目录、启动命令、重启策略。不要在未理解配置时操作真实控制服务。cron 使用分、时、日、月、星期五个时间字段，运行环境与交互式 Shell 可能不同。

## 15. 设备与内核接口（P02-04）⏳

| 知识/命令 | 用途 | 要求 |
|---|---|---|
| `/dev/ttyUSB0`、`/dev/ttyACM0` | 常见串口设备名，实际编号不固定 | 🔴 A |
| `ls /dev/ttyUSB* /dev/ttyACM*` | 查看匹配的串口设备，未匹配可能报错 | 🟠 B |
| `lsusb` | 查看 USB 设备（可能需 usbutils） | 🟠 B |
| `dmesg` | 查看内核消息（可能需要授权） | 🟠 B |
| `dmesg -w` | 持续查看内核消息 | 🔵 C |
| `cat /proc/cpuinfo` | CPU 信息接口 | 🟠 B |
| `cat /proc/meminfo` | 内存信息接口 | 🟠 B |
| `/proc/PID/` | 进程相关信息 | 🟠 B |
| `/sys/class/` | 内核设备类接口 | 🟠 B |
| `udevadm info --name=/dev/ttyUSB0` | 查询设备属性（路径需实际存在） | 🔵 C |
| `sudo usermod -aG dialout "$USER"` | Ubuntu 常见串口组授权方式，需确认设备所属组，重新登录后生效 | 🔵 C |

机器人开发需要理解串口、USB、设备权限、日志和通信程序之间的关系。WSL2 的 USB 设备不一定自动透传，按设备和主机实际支持情况配置；真实硬件调试先遵循团队安全规程。★ 不随意向 `/dev`、`/sys` 或 `/proc/sys` 写入数据。

## 16. 编译工具链与工程排障（P02-05）⏳

| 命令 | 用途 | 要求 |
|---|---|---|
| `sudo apt install build-essential cmake` | 安装常用编译工具及 CMake | 🟠 B |
| `gcc --version` / `g++ --version` | 检查 C/C++ 编译器 | 🔴 A |
| `g++ main.cpp -o app` | 编译并链接简单 C++ 程序 | 🔴 A |
| `./app` | 执行当前目录程序 | 🔴 A |
| `cmake -S . -B build` | 配置独立构建目录 | 🔴 A |
| `cmake --build build` | 构建项目 | 🔴 A |
| `ctest --test-dir build` | 执行已配置的测试 | 🟠 B |
| `make` / `ninja` | 按构建规则执行任务 | 🟠 B |
| `gdb ./app` | 启动调试器 | 🔵 C |
| `ldd ./app` | 查看可信动态链接程序的库依赖 | 🔵 C |
| `pkg-config` | 查询库编译、链接参数 | 🔵 C |

CMake 负责配置与生成构建规则，编译器负责编译和链接，make/Ninja 等负责按规则调度。C++ 与 CMake 深入教学另设专题；此处先建立环境认知。

### 常见排障路径

| 症状 | 优先检查 |
|---|---|
| command not found | 拼写 → `command -v` → PATH → 是否安装 |
| Permission denied | `whoami` → `ls -l` → 父目录权限 → 是否需要授权 |
| No such file or directory | `pwd` → `ls` → 路径拼写及大小写；脚本还要检查解释器和换行符 |
| ModuleNotFoundError | Python 实际路径 → venv → 安装包名与 import 名称 |
| Address already in use | `ss -lnt` → 对应程序 → 按权限正常停止或换端口 |
| No space left on device | `df -h` → `du -sh`；必要时检查 inode（`df -i`） |
| 服务失败 | `systemctl status` → `journalctl -u` → 工作目录/权限/依赖 |
| 串口打不开 | 设备存在性 → 设备所有权与组 → 是否占用 → WSL 透传情况 |

## 17. 综合实践（P02-06）⏳

目标：在 Ubuntu / WSL2 中独立建立一个 Python 工程，完成目录操作、虚拟环境、Git、脚本、日志与排障。后续再扩展至 C++ 构建和机器人设备环境。

验收清单（待正式教学后执行）：

- [ ] 能识别当前 Shell、系统和工作目录，并在 Windows 与 WSL 路径间转换。
- [ ] 能安全创建、复制、移动、查找和删除专用测试文件。
- [ ] 能读懂 rwx 与数字权限，正确限制敏感文件权限。
- [ ] 能用 APT 安装工具，用 venv 和 pip 安装项目依赖。
- [ ] 能解释 PATH，定位实际调用的 Python 和 Git。
- [ ] 能用管道、重定向与 grep 查看并筛选日志。
- [ ] 能查看进程、正常停止自己的测试进程。
- [ ] 能编写并执行一个包含参数验证和错误处理的 Bash 脚本。
- [ ] 能通过 SSH 连接授权的测试主机，检查基础网络状态。
- [ ] 能检查磁盘、内存、服务状态及日志；理解设备权限。
- [ ] 能构建并运行简单 C++ 工程（学习 CMake 后）。

---

# 第三部分：背诵与复习速查

## 18. 当前应优先记忆（已学 A 级）

```text
pwd                  当前目录
ls / ls -lah         查看目录和隐藏文件详情
cd / cd .. / cd ~    切换目录
mkdir / mkdir -p     创建目录
touch                创建空文件或更新时间戳
cp / cp -r           复制文件或目录
mv                   移动或重命名
rm / rm -i / rm -r   删除（先确认路径）
cat / less           查看内容
tail -f              实时日志
find . -name         查找名称
grep / grep -rn      搜索内容
whoami               当前用户
sudo                 授权提权
chmod u+x            给所有者执行权限
chmod 755            数字权限
apt update           刷新软件包索引
apt upgrade          升级软件包
apt install          安装软件包（通常需 sudo）
```

必记概念：Linux 内核与发行版、Shell/Terminal 区别、WSL2 与 MSYS2 区别、根目录与主目录、绝对/相对路径、大小写、用户与组、r=4/w=2/x=1、APT/venv/pip 分工。

## 19. 后续高频命令索引（尚不要求背）

| 阶段 | 优先记忆关键词 |
|---|---|
| Shell 与 PATH | export、echo、command -v、man、变量与引号 |
| 标准流 | `>`、`>>`、`2>`、管道、`&&`、逻辑或、`$?` |
| 进程 | ps、top、kill、Ctrl+C、后台运行 |
| 脚本 | bash、chmod、if、for、参数、exit |
| Python 工程 | python3、venv、source、pip、Git |
| 资源与网络 | free、df、du、ip、ping、ssh |
| 服务与硬件 | systemctl status、journalctl、设备路径 |
| 编译 | g++、cmake 配置、cmake 构建 |

## 20. 复习记录模板

| 日期 | 章节 | A 级闭卷回忆 | B 级理解 | 上机验证 | 薄弱点 |
|---|---|---|---|---|---|
| | | | | | |

建议复习间隔：学习当天、次日、第3天、第7天、第14天。仅为建议，不是强制日程。每次先回忆，再查资料，最后做一个安全的实际操作。理论讲过不等于熟练，上机通过后再标记掌握。

## 21. 权威资料入口

- GNU Bash Reference Manual：https://www.gnu.org/software/bash/manual/
- GNU Coreutils Manual：https://www.gnu.org/software/coreutils/manual/
- Ubuntu Server Documentation：https://documentation.ubuntu.com/server/
- Microsoft WSL Documentation：https://learn.microsoft.com/windows/wsl/
- Python venv：https://docs.python.org/3/library/venv.html
- OpenSSH 手册：https://www.openssh.com/manual.html
- systemd 手册：https://www.freedesktop.org/software/systemd/man/
- CMake 教程：https://cmake.org/cmake/help/latest/guide/tutorial/

本文依据已讲课程整理，并以通用 Linux 工程知识扩展后续章节；未对本机 Ubuntu/WSL 配置进行实测。版本相关选项以实际系统的 `man`、`--help` 和官方文档为准。
