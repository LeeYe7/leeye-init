# LeeYe Init

面向 Debian、Ubuntu VPS 的中文交互式初始化脚本。当前版本为 **1.2.1**。每次选择一个模块，检查计划后再执行，操作结束会返回菜单。

运行环境需要 Bash 4.3 或更高版本、systemd、APT、GNU coreutils 和 util-linux。已在 Debian 12 和 Ubuntu 24.04 的 amd64 云镜像上做过虚拟机测试。首次操作生产服务器前，请准备好云控制台或其他独立的管理方式，并保留当前 SSH 会话。

## 快速开始

只需将 [`leeye-init`](leeye-init) 复制到服务器，无需构建。在文件所在目录执行以下命令。

```bash
bash leeye-init --version
sudo bash leeye-init --check
sudo bash leeye-init --dry-run
sudo bash leeye-init
```

首次进入菜单会询问是否安装快捷命令。确认后脚本会安装到 `/usr/local/bin/leeye-init`，并创建快捷命令 `/usr/local/bin/ini`。升级时运行新版文件并确认更新，然后用 `ini --version` 复核。普通用户在交互终端执行 `ini` 时会尝试通过 sudo 提权。

如果已有其他程序占用安装路径，脚本会保留原文件并继续进入菜单。此时请使用 `sudo bash ./leeye-init`，下文的 `sudo ini` 也请替换成这个命令。

也可以从 [GitHub 仓库](https://github.com/LeeYe7/leeye-init) 下载 `leeye-init`。运行前先核对脚本内容和版本。若所选版本附带 `SHA256SUMS`，可在同一目录执行 `sha256sum -c SHA256SUMS` 检查文件完整性。

## 命令行

各运行模式互斥。`--help` 和 `--version` 无需提权。

| 命令 | 行为 |
| --- | --- |
| `sudo ini` | 进入主菜单，持有独占写入锁直到退出 |
| `sudo ini --dry-run` | 交互预览，仅使用临时文件，不会要求提供或生成账户密码 |
| `sudo ini --check` | 只读汇总，不安装快捷命令、不创建备份或日志 |
| `sudo ini --restore BATCH` | 检查并恢复指定的已提交批次，与写入菜单共用一把锁 |
| `ini --version`、`ini --help` | 显示版本或帮助 |

`--check` 无失败项时返回 0，警告和未配置项不计作失败。关键查询失败、配置端口未监听等情况返回 1。无效或冲突的命令行参数返回 2。交互模式下，用户取消单项操作会回到菜单，涉及人工恢复或日志写入失败时脚本最终返回非零。

## 菜单与操作顺序

| 菜单 | 功能 | 操作注意事项 |
| --- | --- | --- |
| 1 | 系统更新、安装必要或全能环境 | 识别已安装并锁定版本的包。预览使用现有索引，模拟失败时仍展示计划。实际安装先更新索引 |
| 2 | 管理 UFW | 支持 TCP 和 UDP，自动合并重叠区间。按本机配置核对 OpenSSH 应用的单一 TCP 端口，双栈删除按编号倒序执行 |
| 3 | 修改 SSH 端口 | 依据 `ListenAddress` 展开的端口核对监听。保留新旧端口直至确认新连接，复杂的多地址固定端口配置需人工核对 |
| 4 | 配置 Fail2ban | 核对 SSH 实际监听，并检查服务及 `sshd` jail 的端口、白名单、封禁时间、统计窗口与次数。白名单比对使用系统 Python 3 |
| 5 | 关闭 SSH 密码认证 | 按需在主配置开头单独引入托管的认证文件，保留其他指令的相对顺序。修改前后都要从另一终端验证公钥登录 |
| 6 | 时区与时间同步 | 按 systemd 单元 ID 去重，避免把服务别名算成冲突 |
| 7 | 管理 Swap | 仅处理脚本托管的 `/swapfile` 与唯一完整的 fstab 标记块 |
| 8 | 配置 BBR | 只应用拥塞算法和默认队列两个参数，分别显示运行值和托管持久化状态 |
| 9 | 管理非 root 用户 | 检查密码、公钥、sudo 组和实际提权能力。撤销免密 sudo 前验证账户密码 |
| 99 | 当前状态 | 与 `--check` 使用相同的检查逻辑 |

1. 先运行状态检查，按需通过菜单 1 安装工具。系统更新、软件包安装及用户创建都不能通过配置批次完整撤销。
2. 更换 SSH 端口前，在云安全组和启用中的 UFW 放行新端口。使用菜单 3 后，从新终端登录成功再输入 `SSH PORT OK`。确认旧端口关闭后再清理旧规则，并通过菜单 4 校验 Fail2ban。
3. 使用菜单 9 配置管理员、公钥和 sudo。新账户若使用 SSH 密钥登录及密码 sudo，请在登录凭据菜单选 3，设置本地账户密码及公钥。在另一终端确认登录和提权都正常，再按需进入菜单 5。切换到密码 sudo 时，新终端应验证 `sudo -k true` 后再输入 `SUDO OK`。关闭 SSH 密码认证前后均需输入 `KEY LOGIN OK`。
4. 其他模块按需使用。再次运行菜单 99，复核有效端口、认证范围、时间同步和持久化状态。

**检查范围**　脚本无法代替云安全组或外部客户端的连通性测试。对限来源、接口或复杂的 UFW 规则，无法证明当前来源已放行时会停止操作。SSH 认证检查只涵盖全局默认与显示的用户和来源，其他 `Match` 条件可能不同。会话信息缺失时用回环地址模拟。Ubuntu 的 `ssh.socket` 首次激活前，状态页可能只显示配置和监听，请登录后复查。变更操作仍要求完整的 `sshd -T` 校验。

## 备份、日志与恢复

日志位于 `/var/log/vps-init/<运行时间>-<进程号>.log`。操作批次位于 `/var/backups/vps-init/<运行标识>-<序号>-<模块>/`，内含 `files/`、`manifest.tsv` 和 `transaction.status`。

```bash
sudo ls -1 /var/backups/vps-init
sudo ini --restore BATCH
```

将 `BATCH` 替换为批次目录名。自动恢复只接受 `COMMITTED` 批次。脚本在展示计划、输入 `RESTORE` 后和写入前检查清单与目标摘要。恢复前另建保护批次，恢复本身失败时会尝试还原文件和运行状态。

恢复公钥时，请保留现有会话。旧文件无可用公钥或权限不合格时，先确认备用管理员或控制台可以登录，再输入 `BACKUP ACCESS OK`。脚本会将过宽或所有者不可读的文件权限调整为 `0600`。若恢复的文件包含可用公钥，需从另一终端实际登录后输入 `KEY LOGIN OK`，未确认则撤销本次恢复。

- `PREPARED`、`STAGED` 或 `MANUAL_RECOVERY_REQUIRED` 表示需要核对。请保留当前会话，检查日志、清单、文件和实际服务状态。不要靠修改状态文件强行恢复。
- `ROLLED_BACK` 表示回滚结束。遇到无法确认的状态，脚本会要求人工处理。APT、账户密码、组成员关系和其他已执行的系统命令不在文件恢复范围内。
- Swap 替换期间同时保留原文件与新文件，并预留磁盘空间。替换和删除前会对照已提交批次核对文件身份、大小和 UUID。请保留备份清单。1.2.1 新建的批次可按操作的逆序逐次撤销，人工替换过的文件和缺少身份记录的旧版 Swap 批次需人工核对。恢复重建的是 Swap 的容量与启用状态，不保留内存页数据。
- 原先停用、未设自启且原配置校验已失败的 Fail2ban，恢复时会给出警告并保持停用。重新启用前需检查日志后端和 jail。

## 主要管理路径

| 路径 | 用途 |
| --- | --- |
| `/usr/local/bin/leeye-init`、`/usr/local/bin/ini` | 安装后的主脚本和快捷命令 |
| `/etc/ssh/sshd_config.d/00-vps-init-port.conf` | SSH 端口 |
| `/etc/ssh/sshd_config.d/00-vps-init-auth.conf` | SSH 认证 |
| `/etc/fail2ban/jail.d/vps-init-sshd.local` | Fail2ban SSH jail |
| `/etc/sudoers.d/90-vps-init-<用户名>` | 托管的 sudo 免密码规则 |
| `/etc/modules-load.d/vps-init-bbr.conf`、`/etc/sysctl.d/99-vps-init-bbr.conf` | BBR 模块加载和内核参数 |
| `/swapfile`、`/etc/fstab` | Swap 文件和持久化条目 |

## 维护脚本

直接编辑根目录的 `leeye-init`。修改后可用 `bash -n leeye-init` 检查语法，安装 ShellCheck 后还可运行 `shellcheck leeye-init`。
