# 🚀 ls-plus

<div align="center">

[![Rust](https://img.shields.io/badge/rust-1.74+-orange.svg)](https://www.rust-lang.org)
[![Node.js](https://img.shields.io/badge/node.js-14+-green.svg)](https://nodejs.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-0.0.1-brightgreen.svg)](https://github.com/oppenheimor/ls-plus)

**现代化增强版 `ls` 命令 - 使用 Rust 构建，支持双包管理系统**

*Fast • Beautiful • Configurable • Cross-platform*

</div>

---

## ✨ 功能特性

<table>
<tr>
<td width="50%">

### 🎯 **核心功能**
- 🚀 **极致性能** - Rust 原生构建，性能卓越
- 🎨 **美观输出** - 智能彩色显示，文件类型指示器
- 🔍 **智能过滤** - 多维度文件过滤和搜索
- 📊 **多种格式** - 5种显示格式满足不同需求

</td>
<td width="50%">

### 🛠️ **高级功能** 
- 🌳 **树形视图** - 层次化目录可视化
- ⚙️ **持久配置** - 完整的配置管理系统
- 📦 **Git 集成** - 实时显示版本控制状态
- 🎯 **智能搜索** - 模式匹配与类型过滤

</td>
</tr>
</table>

### 🌟 **独特优势**

| 特性 | 传统 ls | ls-plus |
|------|---------|---------|
| 性能 | 基础 | ⚡ 极快 (Rust) |
| 可视化 | 纯文本 | 🎨 彩色 + 图标 |
| 配置 | 无 | ⚙️ 持久化配置 |
| 格式 | 1-2种 | 📊 5种格式 |
| 搜索 | 无 | 🔍 智能搜索 |
| Git | 无 | 📦 Git 状态 |

---

## 📦 安装方式

### 🟢 方式一：npm 安装 (推荐)

适合 **Node.js 开发者**，无需 Rust 环境：

```bash
# 全局安装
npm install -g @atom/ls-plus

# 使用命令
lsp --help
```

### 🦀 方式二：Cargo 安装

适合 **Rust 开发者**：

```bash
cargo install ls-plus
```

### 🛠️ 方式三：源码构建

```bash
git clone https://github.com/oppenheimor/ls-plus.git
cd ls-plus

# 使用 npm (自动处理 Rust 构建)
npm install

# 或直接使用 Cargo
cargo build --release
```

---

## 🎯 快速开始

### 基础命令对比

| 操作 | 传统命令 | ls-plus 命令 |
|------|----------|--------------|
| 列出文件 | `ls` | `lsp` (npm) / `ls-plus` (cargo) |
| 显示隐藏文件 | `ls -a` | `lsp -a` |
| 详细信息 | `ls -l` | `lsp -l` |
| 人类可读大小 | `ls -lh` | `lsp -l --human-readable` |
| 按时间排序 | `ls -t` | `lsp -t` |
| 树形显示 | `tree` | `lsp tree` |

### 核心功能演示

```bash
# 基础使用
lsp                              # 列出当前目录
lsp /path/to/directory          # 列出指定目录

# 显示选项
lsp -a                          # 显示所有文件(包括隐藏)
lsp -l                          # 详细格式
lsp --human-readable            # 人类可读的文件大小
lsp --icons                     # 显示文件图标

# 排序选项  
lsp -t                          # 按修改时间排序
lsp -r                          # 反向排序
lsp --directories-first         # 目录优先显示

# 颜色控制
lsp --color always              # 强制显示颜色
lsp --color never               # 禁用颜色
lsp --color auto                # 自动检测(默认)
```

---

## 🎨 输出格式

### 支持的显示格式

| 格式 | 命令 | 描述 | 适用场景 |
|------|------|------|----------|
| **Default** | `lsp` | 标准列表显示 | 日常浏览 |
| **Long** | `lsp --format long` | 详细信息显示 | 权限、大小查看 |
| **Tree** | `lsp --format tree` | 层次结构显示 | 目录结构分析 |
| **Grid** | `lsp --format grid` | 网格布局显示 | 充分利用屏幕 |
| **JSON** | `lsp --format json` | 结构化数据输出 | 脚本处理 |

### 文件类型过滤

```bash
# 按类型过滤
lsp --file-type dir             # 仅显示目录
lsp --file-type file            # 仅显示文件
lsp --file-type image           # 仅显示图像文件
lsp --file-type audio           # 仅显示音频文件
lsp --file-type video           # 仅显示视频文件
lsp --file-type archive         # 仅显示压缩文件
lsp --file-type document        # 仅显示文档文件
lsp --file-type exec            # 仅显示可执行文件
lsp --file-type link            # 仅显示符号链接
```

---

## 🌳 高级功能

### 树形视图

```bash
# 基础树形显示
lsp tree                        # 当前目录树形视图
lsp tree /path/to/directory     # 指定目录树形视图

# 控制选项
lsp tree -d 3                   # 限制深度为3层
lsp tree -a                     # 包含隐藏文件
lsp tree -d 2 -a /project       # 组合使用选项
```

### 智能搜索

```bash
# 文件搜索
lsp find "*.js"                 # 搜索JS文件
lsp find "test" /src            # 在src目录搜索包含test的文件
lsp find "config" -i            # 忽略大小写搜索
lsp find "image" -t image       # 只在图像文件中搜索
```

### Git 集成

```bash
# 显示Git状态
lsp --git                       # 显示文件的Git状态
lsp -l --git                   # 详细格式 + Git状态
lsp tree --git                 # 树形视图 + Git状态
```

---

## ⚙️ 配置管理

### 配置命令

| 操作 | 命令 | 描述 |
|------|------|------|
| **查看配置** | `lsp config show` | 显示当前所有配置 |
| **设置配置** | `lsp config set <key> <value>` | 设置配置项 |
| **重置配置** | `lsp config reset` | 恢复默认配置 |
| **编辑配置** | `lsp config edit` | 用编辑器打开配置文件 |

### 常用配置示例

```bash
# 显示设置
lsp config set display.show_icons true
lsp config set display.color_mode always
lsp config set display.human_readable_sizes true
lsp config set display.directories_first true

# 行为设置
lsp config set behavior.git_integration true
lsp config set behavior.follow_symlinks false
lsp config set behavior.sort_by_time false
lsp config set behavior.reverse_sort false

# 图标设置
lsp config set icons.enable_icons true
lsp config set icons.icon_theme default
```

### 配置文件位置

| 操作系统 | 配置文件路径 |
|----------|-------------|
| **Linux/macOS** | `~/.config/ls-plus/config.toml` |
| **Windows** | `%APPDATA%/ls-plus/config.toml` |

### 配置文件结构

```toml
[display]
default_format = "Default"      # 默认显示格式
color_mode = "Auto"            # 颜色模式：Auto/Always/Never
show_icons = false             # 是否显示图标
human_readable_sizes = true    # 人类可读的文件大小
directories_first = true       # 目录优先显示
show_hidden = false           # 显示隐藏文件

[behavior]
follow_symlinks = false       # 跟踪符号链接
git_integration = false       # Git集成
max_depth = null             # 最大递归深度
sort_by_time = false         # 按时间排序
reverse_sort = false         # 反向排序

[icons]
enable_icons = false         # 启用图标
icon_theme = "default"       # 图标主题

[colors]
file_colors = true           # 文件颜色
size_colors = true           # 大小颜色
time_colors = true           # 时间颜色
permission_colors = true     # 权限颜色
```

---

## 📝 目录描述管理

### 描述命令

| 操作 | 命令 | 描述 |
|------|------|------|
| **添加描述** | `lsp describe set "描述内容"` | 为当前目录添加描述 |
| **查看描述** | `lsp describe get` | 查看当前目录描述 |
| **删除描述** | `lsp describe remove` | 删除当前目录描述 |
| **列出所有** | `lsp describe list` | 列出所有目录描述 |
| **搜索描述** | `lsp describe search "关键词"` | 搜索描述内容 |
| **清理** | `lsp describe cleanup` | 清理无效描述 |

### 使用示例

```bash
# 为项目目录添加描述
cd /my-project
lsp describe set "React前端项目，包含用户管理模块"

# 查看描述
lsp describe get

# 搜索包含"React"的描述
lsp describe search "React"

# 列出所有描述
lsp describe list

# 清理不存在目录的描述
lsp describe cleanup
```

---

## 🎯 命令参考

### 主要参数

<table>
<tr>
<th width="25%">参数</th>
<th width="15%">短选项</th>
<th width="15%">长选项</th>
<th width="45%">说明</th>
</tr>
<tr><td><strong>显示所有文件</strong></td><td><code>-a</code></td><td><code>--all</code></td><td>包括隐藏文件（以.开头）</td></tr>
<tr><td><strong>详细格式</strong></td><td><code>-l</code></td><td><code>--long</code></td><td>显示权限、大小、时间等详细信息</td></tr>
<tr><td><strong>人类可读</strong></td><td>-</td><td><code>--human-readable</code></td><td>文件大小显示为 K/M/G 格式</td></tr>
<tr><td><strong>按时间排序</strong></td><td><code>-t</code></td><td><code>--time</code></td><td>按修改时间排序文件</td></tr>
<tr><td><strong>反向排序</strong></td><td><code>-r</code></td><td><code>--reverse</code></td><td>颠倒排序顺序</td></tr>
<tr><td><strong>跟踪链接</strong></td><td><code>-L</code></td><td><code>--follow-links</code></td><td>显示符号链接目标信息</td></tr>
<tr><td><strong>目录优先</strong></td><td>-</td><td><code>--directories-first</code></td><td>目录在文件前显示</td></tr>
<tr><td><strong>显示图标</strong></td><td>-</td><td><code>--icons</code></td><td>为文件类型显示图标</td></tr>
<tr><td><strong>Git状态</strong></td><td>-</td><td><code>--git</code></td><td>显示Git仓库状态</td></tr>
</table>

### 高级选项

<table>
<tr>
<th width="25%">选项</th>
<th width="20%">可选值</th>
<th width="55%">说明</th>
</tr>
<tr><td><code>--color</code></td><td>always/never/auto</td><td>控制颜色输出模式</td></tr>
<tr><td><code>--format</code></td><td>default/long/tree/grid/json</td><td>选择显示格式</td></tr>
<tr><td><code>--file-type</code></td><td>file/dir/image/audio/video/archive/document/exec/link</td><td>按文件类型过滤</td></tr>
<tr><td><code>--max-depth</code></td><td>数字</td><td>限制递归深度</td></tr>
</table>

---

## 🏗️ 双包管理架构

### 架构优势

<table>
<tr>
<th width="15%">特性</th>
<th width="40%">🦀 Rust 包 (Cargo)</th>
<th width="40%">📦 Node.js 包 (npm)</th>
</tr>
<tr>
<td><strong>包名</strong></td>
<td><code>ls-plus</code></td>
<td><code>@atom/ls-plus</code></td>
</tr>
<tr>
<td><strong>命令</strong></td>
<td><code>ls-plus</code></td>
<td><code>lsp</code></td>
</tr>
<tr>
<td><strong>安装</strong></td>
<td><code>cargo install ls-plus</code></td>
<td><code>npm install -g @atom/ls-plus</code></td>
</tr>
<tr>
<td><strong>目标用户</strong></td>
<td>Rust开发者、系统管理员</td>
<td>前端开发者、Node.js用户</td>
</tr>
<tr>
<td><strong>环境需求</strong></td>
<td>Rust 1.74+</td>
<td>Node.js 14+（无需Rust）</td>
</tr>
<tr>
<td><strong>安装方式</strong></td>
<td>源码编译</td>
<td>预构建二进制 + 智能回退</td>
</tr>
</table>

### 技术实现亮点

| 特性 | 实现方式 | 优势 |
|------|----------|------|
| **智能安装** | 自动检测环境，优先本地构建 | 最佳性能 + 兼容性 |
| **跨平台支持** | 自动识别系统架构 | 支持 macOS/Linux/Windows |
| **统一功能** | 相同代码库，一致的命令选项 | 用户体验统一 |
| **开发友好** | 开发环境实时构建 | 快速迭代 |

---

## 🛠️ 开发指南

### 环境需求

<table>
<tr>
<th width="20%">开发方式</th>
<th width="35%">必需环境</th>
<th width="45%">可选环境</th>
</tr>
<tr>
<td><strong>npm 安装</strong></td>
<td>Node.js 14+</td>
<td>无需 Rust 环境</td>
</tr>
<tr>
<td><strong>Cargo 安装</strong></td>
<td>Rust 1.74+</td>
<td>Git (用于Git集成功能)</td>
</tr>
<tr>
<td><strong>源码开发</strong></td>
<td>Rust 1.74+ + Node.js 14+</td>
<td>Git + 代码编辑器</td>
</tr>
</table>

### 构建命令

```bash
# 开发构建
cargo build                     # 调试版本
cargo build --release          # 发布版本

# 运行和测试
cargo run -- /test/path        # 直接运行
cargo test                     # 运行测试
RUST_LOG=debug cargo run       # 带日志运行

# 代码质量
cargo fmt                      # 代码格式化
cargo clippy                   # 代码检查
cargo audit                    # 安全审计
```

### 测试体系

| 测试类型 | 命令 | 覆盖范围 |
|----------|------|----------|
| **单元测试** | `cargo test` | 核心功能逻辑 |
| **集成测试** | `cargo test --test integration_test` | 端到端功能 |
| **特定测试** | `cargo test test_basic_help` | 单个功能点 |

### 项目结构

```
ls-plus/
├── 📂 src/                     # Rust 源代码
│   ├── 🦀 main.rs             # 应用程序入口
│   ├── 🦀 cli.rs              # 命令行接口定义  
│   ├── 🦀 config.rs           # 配置管理系统
│   ├── 🦀 display.rs          # 输出格式化和渲染
│   ├── 🦀 error.rs            # 错误类型和处理
│   ├── 🦀 fs.rs               # 文件系统操作
│   ├── 🦀 git.rs              # Git 集成功能
│   └── 🦀 descriptions.rs     # 目录描述管理
├── 📂 bin/                     # 可执行文件
│   └── 📄 lsp                 # npm 包命令行入口
├── 📂 tests/                   # 测试文件
│   └── 🧪 integration_test.rs # 集成测试
├── 📂 scripts/                 # 构建脚本
│   └── 📄 bump-version.js     # 版本管理
├── 📄 package.json            # npm 包配置
├── 📄 Cargo.toml             # Rust 包配置
├── 📄 install.js             # npm 智能安装脚本
├── 📄 index.js               # npm 包主入口
└── 📄 README.md              # 项目文档
```

---

## 🤝 贡献指南

### 参与方式

1. **🍴 Fork** 仓库到您的账户
2. **🌿 创建** 功能分支 (`git checkout -b feature/AmazingFeature`)
3. **✨ 开发** 新功能或修复bug
4. **🧪 测试** 确保所有测试通过 (`cargo test`)
5. **📝 提交** 变更 (`git commit -m 'Add some AmazingFeature'`)
6. **🚀 推送** 到分支 (`git push origin feature/AmazingFeature`)
7. **📬 创建** Pull Request

### 开发规范

| 类型 | 规范 | 检查命令 |
|------|------|----------|
| **代码格式** | Rust 标准格式 | `cargo fmt` |
| **代码质量** | Clippy 检查通过 | `cargo clippy` |
| **安全性** | 无安全漏洞 | `cargo audit` |
| **测试覆盖** | 新功能需要测试 | `cargo test` |

---

## 🗺️ 发展路线图

### 🎯 近期计划 (v0.1.x)

- [ ] 🔧 **自定义格式化器** - 插件系统支持
- [ ] ☁️ **云存储集成** - 支持主流云存储服务
- [ ] 🔍 **正则表达式搜索** - 高级搜索功能
- [ ] 📊 **性能基准测试** - 内置性能测试工具

### 🚀 中期目标 (v0.2.x)

- [ ] 🛡️ **Shell 自动补全** - bash/zsh/fish 支持
- [ ] 📖 **Man 页面生成** - 标准文档支持
- [ ] 🪟 **Windows 优化** - Windows 特定功能
- [ ] 🌍 **多语言支持** - 国际化界面

### 🌟 长期愿景 (v1.0+)

- [ ] 🤖 **AI 助手集成** - 智能文件管理建议
- [ ] 🔗 **网络文件系统** - 远程文件系统支持
- [ ] 📱 **移动端适配** - 移动设备优化
- [ ] 🎨 **主题系统** - 可定制的界面主题

---

## 📄 许可证

本项目采用 **MIT 许可证** - 详见 [LICENSE](LICENSE) 文件。

---

## 🙏 致谢

感谢以下项目和社区的启发：

- 🦀 **Rust 社区** - 提供了强大的系统编程语言
- 📦 **clap-rs** - 出色的命令行解析库  
- 🌳 **tree** - 树形显示的灵感来源
- 🎨 **exa/eza** - 现代化 ls 的先驱项目

---

<div align="center">

**⭐ 如果这个项目对您有帮助，请给我们一个 Star！**

[🐛 报告Bug](https://github.com/oppenheimor/ls-plus/issues) • 
[💡 功能建议](https://github.com/oppenheimor/ls-plus/issues) • 
[📖 查看文档](https://docs.rs/ls-plus)

Made with ❤️ by [paulchess](https://github.com/oppenheimor)

</div>