# Orca 简体中文语言包（完整增强）

为 Orca ADE 提供完整的简体中文界面。基于 Orca v1.4.326 官方中文资源，并补齐了官方遗漏的 2 个复数形式键，达到 **30,004 / 30,004 条可翻译字符串（100% 覆盖）**。

- 插件 ID：`li513279388.zh-cn-language-pack`
- 类型：`execution: data`（纯翻译数据，不运行代码、不申请任何权限、安装无需审批）
- 语言区域：`zh-CN`
- 显示名称：**简体中文（完整增强）**
- 支持 Orca：`>=1.4.246`（已在 1.4.326 上校验并实测）

## 相比自带中文的改进

Orca v1.4.326 自带的 `zh-CN` 有 30,002 / 30,004 条翻译，缺少：

1. `aiVault.childSessions_one` — 单数子会话计数
2. `wslDriveWorktreeMove.card.onWindowsGit_one` — 单个 WSL 工作区迁移提示（单数形式）

本语言包已补齐这两条，并保留官方原有翻译风格与术语（如 Orca、worktree、Agent 等专有名词不强行翻译）。

## 安装

### 方式 A：Orca 界面（推荐）

1. 打开 Orca → **Settings → Plugins**，确保插件已开启。
2. **Add plugin → From a Git URL…**
3. 输入：`https://github.com/li513279388/orca-zh-cn-language-pack`（或指定 tag：`#v0.1.0`）。
4. 点击 **Install**（纯数据包，无需批准执行权限）。
5. 打开 **Settings → Appearance → Language**（或设置中的语言入口），在语言列表中选择 **简体中文（完整增强）**。部分版本需要重启 Orca 或重新加载窗口后生效。

### 方式 B：Orca CLI

```powershell
$orca = "$env:LOCALAPPDATA\Programs\Orca\resources\bin\orca.exe"
& $orca plugin validate "E:\deepseek -工作区\orca-zh-cn-language-pack"
& $orca plugin install li513279388/orca-zh-cn-language-pack@v0.1.0
```

安装后到 Orca 设置 → Appearance → Language 选择「简体中文（完整增强）」。也可继续使用 Orca 自带的「简体中文」；本增强包补上了 2 个缺失键，其余内容与官方一致。

## 语言包文件格式

`locales/zh-CN.json` 是与 Orca 英文目录结构完全一致的嵌套 JSON：键为界面文案的命名空间路径，值为简体中文翻译。可用 `orca plugin validate` 按当前 Orca 版本的严格规则检查（受保护安全文案、长度上限、换行、双向控制字符等）。

## 维护与更新

- 官方中文更新后，从上游 `src/renderer/src/i18n/locales/zh.json` 重新同步并补齐新增缺失键，提升版本号、打 tag 后推送。
- 本仓库只包含翻译数据，不包含任何可执行代码。

## 许可证

MIT。翻译内容基于 stablyai/orca（MIT）的官方简体中文资源，已保留原项目署名与许可证。
