# 验证方法

## Rust 核心

在仓库根目录使用 rustup 提供的 Cargo。`rust-toolchain.toml` 固定编译器版本并指定 rustfmt 和 Clippy。本机和 GitHub Actions 的 Windows、Linux 作业使用同一组命令：

| 命令 | 预期结果 |
| --- | --- |
| `cargo fmt --check` | 退出码 0，无格式差异。 |
| `cargo clippy --locked --all-targets -- -D warnings` | 所有目标检查通过，零警告。 |
| `cargo test --locked` | 所有测试通过；版本集成测试启动真实的核心进程，检查退出码、标准输出和标准错误。 |

手工检查可执行文件时运行 `cargo run --locked --quiet -p resonance-core -- --version`，预期输出 `resonance-core <工作区版本>`。

### 实现记录（#1）

工作区包含核心可执行文件和预留的协议库。Windows 本机使用 Rust 1.96.0 通过以上三项检查，版本集成测试 1 个通过，手工运行输出 `resonance-core 0.1.0`。

## 嘉立创 CLI 适配器

在工作区根目录使用固定的 Rust 工具链运行 `cargo test --locked -p resonance-eda`。离线测试覆盖版本、错误返回、进程超时、会话归属、工程副本变化及导出内容校验。CI 使用这些测试；GitHub 托管的运行器没有嘉立创桌面客户端。

Windows 实机使用嘉立创专业版 `4.1.123.e61f456f` 和半离线模式，器件库可查询 C25804。Cargo 测试从 PATH 或标准安装目录查找 CLI；自定义安装可将 `RESONANCE_EDA_CLI` 设为可执行文件的绝对路径。以下各命令按顺序运行，分别创建新的临时工程：

| 命令 | 预期结果 |
| --- | --- |
| `cargo test --locked -p resonance-eda --test client -- --ignored --nocapture` | 新建、复制，源目录出现新文件后交付返回冲突，副本保留。 |
| `cargo test --locked -p resonance-eda --test round_trip -- --ignored --nocapture` | 按料号放置 R1、R2，关闭重开后核对原理图和 PCB 网表中的 M0_LINK，取得带坐标的 DRC 违规，导出网表、BOM、坐标与 Gerber。 |
| `cargo test --locked -p resonance-eda --test partial -- --ignored --nocapture` | 第二次放置同名 R1 时返回错误；事务日志有一次写调用和重开后的对账结果，工作副本保留。 |

测试输出给出事务日志目录，成功的完整测试另打印交付的工程清单和四份文件的目录。适配器使用 PADS 网表，核对 BOM 中的位号、数量、料号，核对贴片坐标的毫米单位、位置、面和角度，并读取 Gerber ZIP 的成员和过孔钻孔数据。

### #4 实机证据

2026-12-05 在两个独立新工程上运行 `round_trip`，分别耗时 148.06 秒和 151.29 秒。两次均读回 R1.2 与 R2.1 的连接，PCB 报告 2 条带坐标的违规。两组输出均含 243 字节 PADS 网表、340 字节 BOM、1062 字节坐标表。Gerber 包分别为 5931 和 5926 字节，各有 10 个成员，独立复核 ZIP CRC 通过。每轮创建的 9 个会话均已关闭。

`client` 的源工程变动用例耗时 52.95 秒；`partial` 耗时 65.79 秒，重开后只读回一个 R1，5 个会话全部关闭。以上耗时为单机观测。已验范围为 Windows 国内版的单页、双端网络夹具；其他构建和平台的实机行为仍待验证。
