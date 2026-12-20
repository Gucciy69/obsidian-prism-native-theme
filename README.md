<div align="center">

<img src="assets/logo.svg" width="88" height="88" alt="Obsidian Prism Native Theme Logo" />

# Obsidian Prism Native Theme

**Google Antigravity 纯原生光学棱镜主题插件（免改安装包 · 零 CDP 注入 · 随更新不失效）**

*Pure-native Google Antigravity UI theme plugin inspired by Obsidian Prism's optical aesthetic.*

</div>

---

## 特性亮点 / Highlights

- **100% 原生插件格式**：直接放进 `~/.gemini/config/plugins/` 即可热加载，不修改 `app.asar`，不需要开启远程调试端口（CDP），无常驻后台进程。
- **4 套深浅自动配对预设**（全部通过 WCAG AA 对比度校验）：
  | Preset 名称 | 深色模式（Dark） | 浅色模式（Light） | 氛围基调 |
  | :--- | :--- | :--- | :--- |
  | **`Obsidian Prism`** | **Obsidian Dark**（`#0B0B0E` / `#669DF6`） | **Daylight Crystal**（`#F4F7FB` / `#2563EB`） | 冷调黑曜石 × 白昼冷晶，钴蓝 / 棱镜青 / 紫 / 琥珀光谱 |
  | **`Obsidian Prism Warm`** | **Warm Charcoal**（`#141413` / `#D97757`） | **Warm Alabaster**（`#F6F4EE` / `#B8512D`） | 暖炭玄岩 × 暖白画册，低蓝光陶土与琥珀金 |
- **克制柔和的三层光学壁纸**：
  - **首页（`wallpapers.home`）**：还原原版等宽字符云矩阵 + 柔和光学星云微光 + 细腻水波纹涟漪（无缝循环动态 WebP）。
  - **对话区（`wallpapers.chat`）**：低饱和 `conv-aura` 边缘呼吸光晕，正文与代码块保持清晰易读（纯 SVG，支持 `prefers-reduced-motion`）。
  - **阅读栏（`wallpapers.chatColumn`）**：自适应宽度的两侧光学棱镜竖向细轨 + 输入框顶边彩虹折射线（纯 SVG，支持 `prefers-reduced-motion`）。

---

## 安装方式 / Installation

### Windows (PowerShell)

```powershell
git clone https://github.com/Gucciy69/obsidian-prism-native-theme.git "$HOME\.gemini\config\plugins\obsidian-prism-native-theme"
```

### macOS / Linux

```bash
git clone https://github.com/Gucciy69/obsidian-prism-native-theme.git ~/.gemini/config/plugins/obsidian-prism-native-theme
```

### 启用主题 / Apply Theme

1. 安装后插件会自动加载（若未立即显示，刷新界面或重启一次 Antigravity 桌面客户端）。
2. 打开 **Settings > Appearance > Preset**（或在 **Plugins > Installed > Obsidian Prism Native Theme > Themes** 中点击 **Apply**），选择 **`Obsidian Prism`** 或 **`Obsidian Prism Warm`**。
3. 切换系统/应用深浅模式时，会自动在对应的冷色套组或暖色套组之间平滑配对切换。

---

## 目录结构 / Layout

```text
obsidian-prism-native-theme/
├── plugin.json
├── assets/
│   ├── logo.svg
│   ├── home-{obsidian-dark,warm-charcoal,daylight-crystal,warm-alabaster}.webp
│   ├── chat-{obsidian-dark,warm-charcoal,daylight-crystal,warm-alabaster}.svg
│   └── chat-column-{obsidian-dark,warm-charcoal,daylight-crystal,warm-alabaster}.svg
└── themes/
    ├── obsidian-dark.json
    ├── warm-charcoal.json
    ├── daylight-crystal.json
    └── warm-alabaster.json
```

---

## 致谢与说明 / Credits & Disclaimer

- 视觉配色灵感源自开源项目 [RMvdesi/obsidian-prism](https://github.com/RMvdesi/obsidian-prism)，本仓库为完全独立编写的 Antigravity 原生 `themes/` JSON + SVG 插件实现，不包含任何第三方源码或运行时注入脚本。
- 如需原版的全界面汉化、思考过程实时翻译、元素周期表模型选择器与交互桌宠等增强功能，请直接前往原项目仓库体验。
- Licensed under the [MIT License](./LICENSE).
