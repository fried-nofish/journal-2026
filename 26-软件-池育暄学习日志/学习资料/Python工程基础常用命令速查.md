# Python 工程基础常用命令速查

> 适用环境：Windows 11 + VS Code + PowerShell  
> 版本：V2.0｜整理日期：2026-12-12  
> 用途：作为长期 Python 工程化命令参考库，包含未学习内容。命令默认在项目根目录的 VS Code 终端中执行。

---

## 0. 先记住三条原则

1. **先确认当前使用哪个 Python，再安装依赖。**
2. **优先使用 `python -m pip`，不要在多 Python 环境下盲目使用裸 `pip`。**
3. **每个项目使用自己的 `.venv`；提交源代码和依赖清单，不提交 `.venv`。**

## 1. 查看电脑中有哪些 Python

| 目的 | 命令 | 说明 |
|---|---|---|
| 查看默认 Python 版本 | `python --version` | 查看当前 `python` 命令指向的版本 |
| 查看 Python Launcher 管理的版本 | `py -0p` | Windows 下列出已安装版本及路径（若系统提供 Python Launcher） |
| 查看指定版本 | `py -3.13 --version` | 示例：检查 Python 3.13 是否可用 |
| 查看当前解释器完整路径 | `python -c "import sys; print(sys.executable)"` | 判断当前实际运行的是哪一个 `python.exe` |
| 查看当前 pip 对应位置 | `python -m pip --version` | 检查 pip 是否属于当前解释器/环境 |

如果电脑安装了多个 Python 版本，创建环境前先确认目标版本已经安装。

## 2. 创建虚拟环境 `.venv`

### 使用当前默认 Python 创建

```powershell
python -m venv .venv
```

### 指定 Python 版本创建（Windows）

```powershell
py -3.13 -m venv .venv
```

也可以指定解释器完整路径：

```powershell
& "C:\路径\到\Python313\python.exe" -m venv .venv
```

说明：`venv` 是 Python 标准库中的虚拟环境模块；`.venv` 是环境目录名，名称可以自定义。虚拟环境使用创建它时指定的 Python 解释器版本。

## 3. 激活与退出虚拟环境

### Windows PowerShell（VS Code 默认常见终端）

```powershell
.\.venv\Scripts\Activate.ps1
```

### Windows CMD

```bat
.venv\Scripts\activate.bat
```

激活成功后，终端提示符前通常会出现 `(.venv)`。

退出当前虚拟环境：

```powershell
deactivate
```

### 不激活也可以使用虚拟环境

如果 PowerShell 激活脚本受到执行策略限制，或者不想激活环境，可以直接调用虚拟环境中的解释器：

```powershell
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -m pip install requests
.\.venv\Scripts\python.exe main.py
```

这样可以明确指定使用 `.venv`，不必依赖终端激活状态。

## 4. VS Code 选择项目解释器

1. 在 VS Code 打开项目文件夹。
2. 按 `Ctrl + Shift + P` 打开命令面板。
3. 搜索并选择 `Python: Select Interpreter`。
4. 选择项目目录下 `.venv` 对应的 Python 解释器，通常路径为 `.venv\Scripts\python.exe`。
5. 新开终端并检查解释器路径。

检查命令：

```powershell
python -c "import sys; print(sys.executable)"
python -m pip --version
```

注意：VS Code 选择解释器与终端激活是相关但不同的操作。运行、调试和终端分别都要确认是否使用了预期环境。

## 5. pip 常用命令

以下命令默认在目标项目的虚拟环境已激活时执行。推荐写成 `python -m pip ...`，确保 pip 与当前 `python` 属于同一个环境。

| 目的 | 命令 | 说明 |
|---|---|---|
| 安装包 | `python -m pip install requests` | 安装指定第三方包 |
| 安装指定版本 | `python -m pip install requests==2.32.3` | 安装精确版本；版本号仅作示例 |
| 升级某个包 | `python -m pip install --upgrade requests` | 将指定包升级到可用的新版本 |
| 升级 pip | `python -m pip install --upgrade pip` | 更新当前环境中的 pip |
| 卸载包 | `python -m pip uninstall requests` | 卸载指定包，通常会提示确认 |
| 列出已安装包 | `python -m pip list` | 查看当前环境中的包及版本 |
| 查看包详情 | `python -m pip show requests` | 查看版本、安装位置等信息 |
| 检查依赖冲突 | `python -m pip check` | 检查已安装包的依赖要求是否冲突 |
| 列出可升级包 | `python -m pip list --outdated` | 查看有更新版本的包 |
| 导出当前环境包清单 | `python -m pip freeze` | 输出当前环境中已安装发行包及精确版本 |

### 安装指定版本范围

```powershell
python -m pip install "requests>=2.31,<3.0"
```

在 PowerShell 中，包含 `<` 等字符的版本表达式建议加引号。

## 6. `requirements.txt` 常用操作

### 6.1 从当前环境导出依赖

```powershell
python -m pip freeze > requirements.txt
```

这会把当前环境中已安装的发行包及版本写入 `requirements.txt`。如果文件已经存在，重定向通常会覆盖原内容。

PowerShell 编码提示：新版 PowerShell 通常使用 UTF-8；旧版 Windows PowerShell 5.1 的 `>` 重定向可能生成 UTF-16 文件。如果之后执行 `pip install -r requirements.txt` 时出现编码或解析错误，先检查文件编码。也可以在 PowerShell 中调用 CMD 完成重定向：`cmd /c "python -m pip freeze > requirements.txt"`。

### 6.2 根据依赖清单安装

```powershell
python -m pip install -r requirements.txt
```

### 6.3 一个简单的 requirements.txt 示例

```text
requests==2.32.3
openpyxl>=3.1,<4.0
```

常见版本约束：

| 写法 | 含义 |
|---|---|
| `package==1.2.3` | 固定为指定版本 |
| `package>=1.2.3` | 允许指定版本及更高版本 |
| `package<2.0` | 版本必须低于 2.0 |
| `package!=1.5.0` | 排除指定版本 |
| `package~=1.4.2` | 采用兼容版本约束，具体范围按 PEP 440 规则解释 |

### 6.4 `pip freeze` 与 `requirements.txt` 的区别

- `pip freeze`：命令，读取当前环境并输出已安装发行包及版本。
- `requirements.txt`：文本文件，保存项目安装依赖时使用的清单。
- `pip freeze` 会列出当前环境中的已安装发行包（默认略去部分引导工具），不会自动区分哪些是你直接安装的、哪些是其他包带来的传递依赖。因此最好在项目专属、相对干净的 `.venv` 中生成清单，并检查结果。

## 7. 从零恢复一个项目环境

假设项目目录中有 `main.py` 和 `requirements.txt`：

```powershell
# 1. 指定 Python 版本创建虚拟环境
py -3.13 -m venv .venv

# 2. 激活虚拟环境
.\.venv\Scripts\Activate.ps1

# 3. 升级当前环境中的 pip（可选但常用）
python -m pip install --upgrade pip

# 4. 安装项目依赖
python -m pip install -r requirements.txt

# 5. 检查依赖是否存在冲突
python -m pip check

# 6. 运行项目
python main.py
```

这能恢复清单中声明的 Python 包依赖，但不保证不同操作系统、Python 版本、系统级库或外部服务的环境完全相同。项目还应记录适用的 Python 版本及其他必要配置。

## 8. 更换 Python 版本或重建虚拟环境

虚拟环境创建后，不能仅靠在 VS Code 中切换解释器就把它原地变成另一个 Python 版本。

通常做法是：

1. 退出虚拟环境：`deactivate`。
2. 删除旧 `.venv` 文件夹（确认路径是项目虚拟环境，不要误删其他目录）。
3. 用目标 Python 版本重新创建 `.venv`。
4. 激活新环境。
5. 根据 `requirements.txt` 重新安装依赖。

示例：

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## 9. 常见问题快速排查

### 问题A：安装了包，代码仍提示 `ModuleNotFoundError`

依次检查：

```powershell
python -c "import sys; print(sys.executable)"
python -m pip --version
python -m pip show 包名
```

常见原因：包安装到了另一个 Python 环境；VS Code 选择了错误解释器；安装发行名称与代码导入名称不同。

### 问题B：不知道当前终端是不是 `.venv`

```powershell
python -c "import sys; print(sys.executable)"
```

路径应指向当前项目的 `.venv\Scripts\python.exe`。

### 问题C：`pip` 与 `python` 似乎不属于同一个环境

不要继续使用裸 `pip` 猜测，改用：

```powershell
python -m pip --version
python -m pip install 包名
```

### 问题D：安装后出现依赖冲突

```powershell
python -m pip check
python -m pip show 包名
```

查看冲突包和版本要求。不要为了消除提示就盲目升级或降级所有包；先确认项目需要的版本范围，再调整并重新测试。

### 问题E：包名和 import 名称不同

常见例子：

| pip 安装名称 | Python 导入名称 |
|---|---|
| `Pillow` | `PIL` |
| `opencv-python` | `cv2` |
| `beautifulsoup4` | `bs4` |
| `PyYAML` | `yaml` |

## 10. `.venv` 与 Git 的协作提醒

Git 完整操作见下文。基本原则：`.venv` 通常不应提交到 Git 仓库，而 `requirements.txt` 通常应随项目提交。

未来的 `.gitignore` 至少可以包含：

```gitignore
.venv/
__pycache__/
*.py[cod]
.env
```

其中 `.env` 可能保存密钥或本地配置，不应把真实密钥提交到公开仓库。`.gitignore` 只影响 Git 对未追踪文件的忽略规则，不会自动删除已经被 Git 追踪的文件。

## 11. 最常用命令速记区

```powershell
# 查看 Python 版本与路径
python --version
py -0p
python -c "import sys; print(sys.executable)"

# 指定版本创建虚拟环境
py -3.13 -m venv .venv

# 激活 / 退出（PowerShell）
.\.venv\Scripts\Activate.ps1
deactivate

# pip 常用操作
python -m pip install 包名
python -m pip install --upgrade 包名
python -m pip uninstall 包名
python -m pip list
python -m pip show 包名
python -m pip check
python -m pip freeze

# 导出 / 恢复依赖
python -m pip freeze > requirements.txt
python -m pip install -r requirements.txt
```

---

## 12. PowerShell 与终端基础

| 用途 | 命令 |
|---|---|
| 当前路径 | `Get-Location` |
| 列出文件（含隐藏） | `Get-ChildItem -Force` |
| 切换目录 | `Set-Location "D:\Code"` |
| 创建目录 | `New-Item -ItemType Directory demo` |
| 读文本 | `Get-Content README.md` |
| 查找文本 | `Select-String -Path *.py -Pattern "import"` |
| 查看命令实际路径 | `Get-Command python -All` |
| 查看 PATH | `$env:Path` |
| 设置当前终端变量 | `$env:APP_ENV = "dev"` |
| 清除当前终端变量 | `Remove-Item Env:APP_ENV` |
| 上一条外部程序退出码 | `$LASTEXITCODE` |
| 结束前台程序 | `Ctrl+C` |
| 复制文件 | `Copy-Item source.txt backup.txt` |
| 查看帮助 | `Get-Help Copy-Item -Examples` |

删除、覆盖、递归操作先确认路径；不要复制陌生脚本直接运行。PowerShell 的 `&` 用于执行带引号的程序路径。

## 13. Git：仓库、三区与提交

Git 是版本控制工具，GitHub 是远程托管服务。工作区 → 暂存区 → 本地提交 → 远程仓库。

| 用途 | 命令 |
|---|---|
| 检查安装 | `git --version` |
| 配置提交身份 | `git config --global user.name "Your Name"` |
| 配置邮箱 | `git config --global user.email "your-email@example.com"` |
| 查看配置来源 | `git config --list --show-origin` |
| 初始化 | `git init -b main` |
| 克隆 | `git clone <仓库URL>` |
| 状态 | `git status -sb` |
| 工作区差异 | `git diff` |
| 暂存区差异 | `git diff --staged` |
| 暂存指定文件 | `git add main.py` |
| 暂存全部变化 | `git add -A`（先检查状态） |
| 提交 | `git commit -m "feat: add Excel export"` |
| 历史图 | `git log --oneline --graph --decorate --all` |
| 查看某次提交 | `git show <提交ID>` |
| 查看跟踪文件 | `git ls-files` |
| 查看仓库根目录 | `git rev-parse --show-toplevel` |

提交信息常见前缀：feat 新功能、fix 修复、docs 文档、refactor 重构、test 测试、chore 工程维护。不是 Git 强制规定。

## 14. Git：分支、合并、远程协作

| 用途 | 命令 |
|---|---|
| 查看全部分支 | `git branch -a` |
| 新建并切换 | `git switch -c feature/excel` |
| 切换 | `git switch main` |
| 旧式切换写法 | `git checkout main` |
| 合并分支 | `git merge feature/excel` |
| 删除已合并分支 | `git branch -d feature/excel` |
| 查看远程 | `git remote -v` |
| 添加远程 | `git remote add origin <仓库URL>` |
| 修改远程地址 | `git remote set-url origin <仓库URL>` |
| 下载远程更新（不合并） | `git fetch origin` |
| 仅快进拉取 | `git pull --ff-only` |
| 首次推送并设置上游 | `git push -u origin main` |
| 后续推送 | `git push` |
| 查看上游 | `git branch -vv` |
| 标签 | `git tag -a v1.0.0 -m "Release 1.0.0"` |
| 推送标签 | `git push origin v1.0.0` |

`<仓库URL>` 等为占位符，替换后再执行。GitHub 可使用 HTTPS 凭据管理器或 SSH；不要在 URL、源码、终端日志中暴露令牌。PR 通常通过 GitHub 网页发起；仓库成员权限与分支保护由维护者决定。

冲突：`git status` → 编辑冲突文件（删除冲突标记并保留正确内容）→ `git add <文件>` → `git commit`（普通 merge）。放弃未完成合并：`git merge --abort`。Rebase 时使用 `git rebase --continue` / `git rebase --abort`；不随意改写共享分支历史。

## 15. Git：撤销与恢复（注意数据安全）

| 场景 | 命令及注意 |
|---|---|
| 取消暂存但保留修改 | `git restore --staged main.py` |
| 放弃未暂存修改 | `git restore main.py`（会丢失该文件工作区修改） |
| 撤销已提交变更，生成新提交 | `git revert <提交ID>`（共享分支优先） |
| 临时保存修改 | `git stash push -u -m "work in progress"` |
| 查看临时保存 | `git stash list` |
| 恢复且保留 stash | `git stash apply` |
| 查看本地引用历史 | `git reflog` |
| 从旧提交创建恢复分支 | `git branch recovery <提交ID>` |
| 预览未跟踪文件清理 | `git clean -nd` |

`git reset --hard`、`git clean -fd`、强制推送可能造成数据丢失或覆盖协作者工作，不作为日常默认命令。先备份、查状态、确认目标。已推送的密钥必须立即撤销/轮换，仅删除文件不够。

## 16. .gitignore / .gitattributes / 项目目录

建议 `.gitignore`：

```gitignore
.venv/
.venv*/
__pycache__/
*.py[cod]
.pytest_cache/
.ruff_cache/
.mypy_cache/
.coverage
htmlcov/
build/
dist/
*.egg-info/
.env
.env.*
!.env.example
*.log
```

已经跟踪的虚拟环境，在确认后使用 `git rm -r --cached .venv`（只从索引移除，再提交；不删除磁盘目录）。`git check-ignore -v <文件>` 可检查忽略原因。

`.gitattributes` 示例：

```gitattributes
* text=auto
*.py text eol=lf
*.sh text eol=lf
*.bat text eol=crlf
*.png binary
*.xlsx binary
```

规则变更后如需统一已有文件，先备份并审查 `git add --renormalize .` 的暂存差异。

建议项目结构（小工具可简化）：

```text
project/
  src/mytool/__init__.py
  src/mytool/cli.py
  tests/test_cli.py
  pyproject.toml
  README.md
  .gitignore
  .gitattributes
  .env.example
```

## 17. Python 模块、包、命令行入口

| 用途 | 命令 |
|---|---|
| 运行脚本 | `python main.py` |
| 以模块运行 | `python -m mytool.cli` |
| 执行短代码 | `python -c "import sys; print(sys.path)"` |
| 检查模块位置 | `python -c "import requests; print(requests.__file__)"` |
| 查看模块帮助 | `python -m pydoc pathlib` |
| 可编辑安装本地项目 | `python -m pip install -e .` |
| 安装本地项目及开发依赖组（extras） | `python -m pip install -e ".[dev]"` |
| 命令行帮助 | `python main.py --help`（程序需实现） |

常规包使用 `__init__.py`，命名空间包可例外。`python -m` 与直接运行文件的导入上下文可能不同。避免项目文件命名为 `json.py`、`requests.py` 等遮蔽依赖。CLI 推荐标准库 `argparse`，入口使用 `if __name__ == "__main__":`；返回码 0 表示成功，非 0 表示失败。

## 18. 现代项目配置：pyproject.toml

示例（需按真实项目修改）：

```toml
[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[project]
name = "mytool"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["openpyxl>=3.1,<4"]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy", "build"]

[project.scripts]
mytool = "mytool.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
```

`pyproject.toml` 声明构建、项目元数据与直接依赖；`requirements.txt` 可用于安装清单或固定部署版本；锁文件用于更严格地记录解析结果。三者不完全等价。命令入口在安装之后可用，目标函数需自行实现。

## 19. uv / Conda：替代环境工具（按需学习）

以下工具需要另行安装，不要求所有项目混用。已有 venv/pip 项目不必强制迁移。

| uv 用途 | 命令 |
|---|---|
| 检查版本 | `uv --version` |
| 安装 Python | `uv python install 3.13` |
| 创建环境 | `uv venv --python 3.13` |
| 初始化新项目 | `uv init` |
| 添加依赖 | `uv add requests` |
| 添加开发依赖 | `uv add --dev pytest` |
| 移除依赖 | `uv remove requests` |
| 同步项目与锁文件 | `uv sync` |
| 禁止锁文件变化的同步 | `uv sync --locked` |
| 运行 | `uv run python main.py` |
| 更新锁文件 | `uv lock --upgrade`（需重新测试） |

uv 项目通常提交 `pyproject.toml`、`uv.lock`，不提交 `.venv`。

| Conda 用途 | 命令 |
|---|---|
| 环境列表 | `conda env list` |
| 创建 | `conda create -n demo python=3.13` |
| 激活/退出 | `conda activate demo` / `conda deactivate` |
| 安装 | `conda install numpy` |
| 查看包 | `conda list` |
| 导出显式请求历史 | `conda env export --from-history > environment.yml` |
| 按清单创建 | `conda env create -f environment.yml` |

Conda 适合涉及非 Python 系统依赖的环境；使用 pip 前确认激活了正确 Conda 环境。历史导出不是精确锁定，也可能遗漏 pip 依赖。

## 20. pip 进阶与安装来源

| 用途 | 命令 |
|---|---|
| 安装多个包 | `python -m pip install requests openpyxl` |
| 下载离线包 | `python -m pip download -r requirements.txt -d wheelhouse` |
| 本地离线安装 | `python -m pip install --no-index --find-links wheelhouse -r requirements.txt` |
| 安装 wheel | `python -m pip install ./dist/your_package.whl` |
| 构建依赖 wheel | `python -m pip wheel -r requirements.txt -w wheelhouse` |
| 缓存信息 | `python -m pip cache info` |
| 查看配置 | `python -m pip config debug` |
| 检查解析方案（不安装） | `python -m pip install --dry-run -r requirements.txt` |
| 约束安装版本 | `python -m pip install -r requirements.txt -c constraints.txt` |

离线包必须匹配目标平台与 Python ABI；不要使用陌生镜像、关闭 TLS 校验或随意安装同名包。依赖有冲突时先分析要求，必要时拆分项目环境；`pip check` 不替代运行测试。`~=1.4.2` 等价于 `>=1.4.2,==1.4.*`。

## 21. 调试、日志与性能

| 用途 | 命令/操作 |
|---|---|
| 语法编译检查 | `python -m compileall src` |
| 命令行调试 | `python -m pdb main.py` |
| pdb 常用 | `n` 下一行、`s` 进入、`c` 继续、`p 表达式`、`q` 退出 |
| VS Code 调试 | F5，断点 F9，单步 F10，进入 F11 |
| 性能分析 | `python -m cProfile -s cumulative main.py` |
| 简单计时 | `python -m timeit "sum(range(1000))"` |
| 崩溃诊断 | `python -X faulthandler main.py` |

日志用 `logging`，区分 DEBUG/INFO/WARNING/ERROR/CRITICAL；异常处理处使用 `logging.exception` 可记录 traceback。日志中不得记录密钥、隐私或完整敏感输入。

## 22. 自动化测试与代码质量

安装工具（开发环境）：`python -m pip install pytest pytest-cov ruff mypy`。

| 用途 | 命令 |
|---|---|
| 运行全部 pytest 测试 | `python -m pytest` |
| 简洁输出 | `python -m pytest -q` |
| 指定文件 | `python -m pytest tests/test_cli.py` |
| 按名称筛选 | `python -m pytest -k export` |
| 首次失败停止 | `python -m pytest -x` |
| 覆盖率 | `python -m pytest --cov=mytool --cov-report=term-missing` |
| 标准库测试 | `python -m unittest discover -s tests` |
| Ruff 检查 | `python -m ruff check .` |
| 自动修复可修项 | `python -m ruff check . --fix`（审查差异） |
| 格式化 | `python -m ruff format .` |
| 仅检查格式 | `python -m ruff format --check .` |
| 类型检查 | `python -m mypy src` |

测试覆盖正常、边界、错误、重复执行与数据安全；真实文件操作用临时目录/副本。覆盖率高不等于程序正确。pytest 的 `tmp_path` 可提供隔离测试目录。

## 23. 构建、安装与交付

| 用途 | 命令 |
|---|---|
| 安装构建工具 | `python -m pip install build twine` |
| 构建 sdist/wheel | `python -m build` |
| 校验构建产物 | `python -m twine check dist/*` |
| 安装生成的 wheel | `python -m pip install <wheel文件路径>` |
| 安装 PyInstaller | `python -m pip install pyinstaller` |
| 打包命令行程序 | `python -m PyInstaller --onedir main.py` |
| 单文件 exe | `python -m PyInstaller --onefile main.py` |
| GUI 不显示控制台 | `python -m PyInstaller --windowed main.py`（GUI 程序才使用） |

打包需在目标平台测试；PyInstaller 不是通用跨平台编译器，可能需要补资源及隐藏导入。发布前在干净环境运行，核对许可证、依赖、安全及交付约定。README 记录安装、使用、示例、配置与故障排查；ZIP 不包含虚拟环境、缓存、真实密钥及无关数据。

## 24. Linux / WSL 常用工程命令

PowerShell 管理 WSL：`wsl --status`、`wsl -l -v`、`wsl`、`wsl --shutdown`（停止正在运行的发行版和 WSL 进程）。安装需视系统权限与配置使用 `wsl --install`。

| Linux shell 用途 | 命令 |
|---|---|
| 查看路径/文件 | `pwd` / `ls -la` |
| 切换目录 | `cd ~/project` |
| 创建目录 | `mkdir -p project` |
| 查看内容 | `cat README.md` / `less README.md` |
| 查找 | `find . -name '*.py'` |
| 搜索文本 | `grep -R -n 'import' src` |
| 查找解释器 | `command -v python3` |
| 虚拟环境 | `python3 -m venv .venv` |
| 激活 | `source .venv/bin/activate` |
| 变量 | `export APP_ENV=dev` |
| 上条命令退出码 | `echo $?` |
| 进程查看 | `ps aux` |
| 网络请求 | `curl -I https://example.com` |
| 磁盘空间 | `df -h` |

Linux 和 Windows 的虚拟环境不可直接共享。不要盲用 `sudo pip` 或 `rm -rf`。WSL 项目尽量在 Linux 文件系统中开发，跨系统访问时留意权限与换行。

## 25. 配置与密钥、HTTP 基础

PowerShell 设置临时非敏感配置：`$env:APP_ENV = "dev"`。Python 通过 `os.environ` 或 `os.getenv` 获取；`.env` 并非 Python 自动加载，若使用 python-dotenv 需显式加载。`.env.example` 只放占位符，不提交真实凭据。

| 用途 | 命令 |
|---|---|
| 安装 dotenv | `python -m pip install python-dotenv` |
| HTTP 响应头检查 | `curl.exe -I https://example.com` |
| GET 测试 | `Invoke-RestMethod -Uri "https://example.com"`（返回类型取决于响应） |
| 本地静态文件服务器 | `python -m http.server 8000 --bind 127.0.0.1` |

静态服务器仅用于开发测试，先确认当前目录无敏感文件；不用作生产服务。HTTP 客户端应设置 timeout，检查状态码和异常，避免日志泄露 Authorization。

## 26. CI：GitHub Actions 最小示例

文件 `.github/workflows/ci.yml`（新建工作流前核验动作版本；以下为基础示例）：

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.13'
      - run: python -m pip install -e '.[dev]'
      - run: python -m ruff check .
      - run: python -m pytest
```

假定项目已按第18节配置。使用最小权限、受信任的第三方动作（生产环境宜固定审核过的 commit SHA），不向来自不可信 PR 的代码提供秘密。CI 失败先读日志，不直接关闭检查。

## 27. Docker 基础（可选进阶）

需安装并启动 Docker。示例 Dockerfile（requirements.txt 与 main.py 已存在）：

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "main.py"]
```

`.dockerignore` 至少排除 `.venv`、`.git`、`.env`、缓存及敏感数据。生产镜像还需非 root 用户、镜像版本固定、安全扫描与运行配置。

| 用途 | 命令 |
|---|---|
| 查看版本 | `docker version` |
| 构建 | `docker build -t mytool:local .` |
| 临时运行 | `docker run --rm mytool:local` |
| 查看容器 | `docker ps -a` |
| 查看日志 | `docker logs <容器ID>` |
| 查看镜像 | `docker images` |
| Compose 配置检查 | `docker compose config` |
| Compose 启动 | `docker compose up -d` |
| Compose 停止 | `docker compose down` |

不要盲目执行 prune 或挂载整台主机目录；容器不是绝对安全边界。

## 28. 完整项目交付检查表

1. 确定需求、支持平台、Python 版本与验收标准。
2. 新建仓库与独立环境，提交忽略规则、README、依赖定义。
3. 按模块开发，使用 Git 小步提交，正确处理异常与日志。
4. 测试正常及失败路径，检查格式、类型、依赖与密钥。
5. 从干净环境重建并运行测试；必要时打包或部署。
6. 核查交付物、说明书、版本标签及已知限制。

## 29. 官方参考入口

- Python venv：https://docs.python.org/3/library/venv.html
- pip：https://pip.pypa.io/en/stable/
- Packaging：https://packaging.python.org/
- Git：https://git-scm.com/docs
- GitHub：https://docs.github.com/
- uv：https://docs.astral.sh/uv/
- Conda：https://docs.conda.io/
- pytest：https://docs.pytest.org/
- Ruff：https://docs.astral.sh/ruff/
- mypy：https://mypy.readthedocs.io/
- VS Code：https://code.visualstudio.com/docs/python/python-tutorial
- WSL：https://learn.microsoft.com/windows/wsl/
- Docker：https://docs.docker.com/

## 30. 使用边界

V2.0 为长期工程化资料库，不按已学习进度限制。未学内容也纳入参考，但不自动计入学习记录、能力等级或验收。示例版本、路径、仓库和项目配置需按实际替换；不同工具版本的可用参数以本机 `--help` 和官方文档为准。本手册覆盖通用 Python 工程工作流，并非所有框架、云平台、数据库和专业工程命令的穷尽清单。后续按真实项目扩充。
