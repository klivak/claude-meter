# ⚡ ClaudeMeter

> [English](README.md) · [Español](README.es.md) · [Português](README.pt-BR.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Українська](README.uk.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **简体中文**

**适用于 Windows 和 macOS 的 Claude AI 实时用量监控工具。** 直接在任务栏通知区域或菜单栏中随时掌握订阅额度。

ClaudeMeter 是一款超轻量的 Rust 应用。无需打开浏览器，即可查看 5 小时会话、每周限额以及 Sonnet 和 Opus 配额。

[项目网站](https://klivak.github.io/claude-meter/) · [下载](https://github.com/klivak/claudemeter/releases/latest) · [源代码](https://github.com/klivak/claudemeter)

![ClaudeMeter 浅色主题仪表盘](screenshots/dashboard-light-v5.1.png)

## 快速开始

1. 安装 [Claude Code](https://claude.ai/download)，并通过 `claude` 登录一次。
2. 从[发布页面](https://github.com/klivak/claudemeter/releases/latest)下载 ClaudeMeter。
3. 在 Windows 上运行 `claudemeter.exe`；在 macOS 上解压 `ClaudeMeter-macos-arm64.app.zip`，然后将应用移到 `/Applications`。
4. 在 Windows 通知区域或 macOS 菜单栏中找到它的图标。

无需任何配置：系统会自动识别你的订阅计划，并立即开始监控。

## 功能

- Claude 限额：5 小时会话、每周、Sonnet、Opus，以及今后新增的指标。
- 可选的 Codex 区块，读取 `~/.codex` 中的本地日志。
- 动态托盘图标：可选百分比、圆环、条形或饼图，颜色随用量变化。
- 最小、标准、详细三种仪表盘布局，并提供 24 小时、7 天和 30 天的使用历史。
- 主题：自动、浅色、深色、午夜和日落。
- 可自定义的通知、开机自启、CSV/JSON 导出，以及悬浮迷你小组件。
- 界面支持 40 种语言。

## 隐私与登录

ClaudeMeter 不会索要密码或 API 密钥。它使用 Claude Code 已在本地保存的 OAuth 令牌，并且只连接 `api.anthropic.com` 来获取你的用量数据。没有任何遥测。

令牌会从 `~/.claude/.credentials.json`、Windows 凭据管理器或 macOS 钥匙串中读取。ClaudeMeter 绝不会修改这些凭据。

## 平台

| 平台 | 推荐发行包 |
|---|---|
| Windows 10/11 | 便携版 `claudemeter.exe` |
| macOS 12+ (Apple Silicon) | `ClaudeMeter-macos-arm64.app.zip` |

这是一款原生应用，不包含 Electron、.NET、Java、Python 或 Node.js。典型内存占用为 3–8 MB。

## 校验下载文件

未签名的 Rust 二进制文件可能会触发杀毒软件的启发式误报。请只从 [GitHub Releases](https://github.com/klivak/claudemeter/releases/latest) 下载，并将 SHA-256 值与二进制文件旁发布的 `.sha256` 文件进行比对：

```powershell
Get-FileHash .\claudemeter.exe -Algorithm SHA256
Get-Content .\claudemeter.exe.sha256
```

## 从源代码构建

```bash
git clone https://github.com/klivak/claudemeter.git
cd claudemeter
cargo build --release
```

在 macOS 上，运行 `sh scripts/build-macos-app.sh` 即可生成应用包。完整的技术文档、配置说明和常见问题请参阅[英文 README](README.md)。

## 许可证

[MIT](LICENSE) – 可免费用于个人和商业用途。

Claude 是 Anthropic 的商标。ChatGPT 是 OpenAI 的商标。ClaudeMeter 是独立的开源项目，与上述公司没有任何官方关联。
