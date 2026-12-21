<div align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Starprism Logo" />
  <h1>Starprism（星棱狐影）</h1>
  <p>Paired Dark &amp; Light Antigravity UI theme plugin with 4K UHD (3840×2160) WebP Home wallpapers and responsive bottom-right anchored Chat SVG wallpapers.</p>
</div>

深浅双模式配对 UI 主题插件，灵感取自**长春花蓝 → 紫罗兰 → 兰花粉**渐变长发、异色瞳（樱粉 × 星金）、深靛紫星空宽袖、珍珠熏衣草白裙装与四角晶星意象，配有 **`3840×2160`（4K UHD）** 猫猫主题 Home 壁纸，以及**打开侧边窗口不裁切消失**的响应式右下角锚定 Chat 壁纸。

## 壁纸预览

| 模式 | Home 首页 | Chat 对话区（右下角独立留白） |
| :--- | :---: | :---: |
| **Dark（暮靛紫夜）** | ![Home Dark](assets/home-dark.webp) | ![Chat Dark](assets/chat-dark.webp) |
| **Light（星光熏昼）** | ![Home Light](assets/home-light.webp) | ![Chat Light](assets/chat-light.webp) |

## 安装方式

### Windows（PowerShell）

```powershell
git clone https://github.com/Sa3ura/starprism-theme.git "$env:USERPROFILE\.gemini\config\plugins\starprism-theme"
```

### macOS / Linux

```bash
git clone https://github.com/Sa3ura/starprism-theme.git "$HOME/.gemini/config/plugins/starprism-theme"
```

> 若客户端之前已缓存插件列表，刷新界面或重启一次客户端后即可在 **Customizations / Plugins** 中看到 **Starprism**。

## 使用与切换

- **应用主题**：打开插件详情页 **Starprism**，在 **Themes** 栏点击主题卡片上的 **Apply**。
- **切换深浅 / 恢复默认**：在 **Settings > Appearance > Preset** 中切换 `Starprism`（Dark / Light）或切回 `Default`。
- **热更新**：修改 `themes/*.json` 或替换 `assets/` 中的资源后会自动重载，无需重启。

## 目录结构

```text
starprism-theme/
├── plugin.json                 # 插件元数据
├── README.md                   # 说明与安装指引
├── LICENSE                     # MIT License
├── themes/
│   ├── starprism-dark.json     # 深色模式（暮靛紫夜）
│   └── starprism-light.json    # 浅色模式（星光熏昼）
└── assets/
    ├── logo.svg                # 长春花蓝→紫罗兰猫耳 + 异色瞳 + 晶星图标
    ├── home-dark.webp          # 3840×2160 4K 深色 Home 壁纸
    ├── home-light.webp         # 3840×2160 4K 浅色 Home 壁纸
    ├── chat-dark.svg           # 响应式右下角锚定深色 Chat 壁纸（内嵌 1:1 裁切自 4K 的 WebP）
    ├── chat-light.svg          # 响应式右下角锚定浅色 Chat 壁纸（内嵌 1:1 裁切自 4K 的 WebP）
    ├── chat-dark.webp          # 3840×2160 4K 深色 Chat 原图（供 README 预览）
    └── chat-light.webp         # 3840×2160 4K 浅色 Chat 原图（供 README 预览）
```

## 常见微调项

1. **调整 Chat 右下角猫猫存在感与窄屏透明度**
   - 编辑 `themes/starprism-dark.json` / `themes/starprism-light.json` 中的 `wallpapers.chat.opacity`（范围 `(0, 1]`，当前深色 `0.68`、浅色 `0.7`）。
   - 若想单独微调打开侧边窗口变窄时的淡出档位，可修改 `assets/chat-dark.svg` / `assets/chat-light.svg` 顶部 `<style>` 中的 `@media (max-aspect-ratio: ...)`（当前 `<= 1.5` 为 `0.72`、`<= 1.1` 为 `0.48`、`<= 0.8` 为 `0.42`）。
   - 如果开启了 **Strong contrast**（系统会额外叠加 `55%` 背景遮罩），可适当调高 `opacity` 至 `0.75–0.9`。
2. **调整 Home 发光强度**
   - 编辑 `seeds.homeGlow`（8 位含透明通道 Hex，当前深色 `#8e86ff38`、浅色 `#998cff2e`）。
3. **调整代码高亮饱和度**
   - 直接修改 `syntax` 对象下对应 Prism Token（均为 6 位 `#rrggbb` 格式）。

## 对比度基准（WCAG AA）

- `Starprism Dark`：`fg/bg = 15.52`、`fg/card = 13.92`、`primaryForeground/primary = 7.32`、强调色最低 `6.65`、注释最低 `4.71`
- `Starprism Light`：`fg/bg = 14.24`、`fg/card = 15.27`、`primaryForeground/primary = 6.00`、强调色最低 `4.81`、注释最低 `5.33`

## 版本记录

- `v2.3.0`：Chat 壁纸升级为无 `viewBox` 响应式右下角锚定 SVG（`assets/chat-dark.svg` / `assets/chat-light.svg`，内嵌 `1:1` 紧裁切自 4K 原图的高清 WebP，`331.7 KiB` / `321.1 KiB`）；打开侧边窗口或分屏变窄时人物平滑等比缩小并按 `@media (max-aspect-ratio)` 分档降透明，不再被居中 `object-cover` 裁掉；同步修正 `README.md` 浅色强调色对比度记录（`5.05` → `4.81`）。保留 `chat-*.webp` 供 README 预览。
- `v2.2.0`：按实机全屏截图精准将 Chat 猫猫移至右侧完全空闲留白区（`x ≈ 68%–98.5%`，零正文/代码块/输入框遮挡，且避开右上角 `Overview`），并适度提高透明度（深色 `0.68`、浅色 `0.7`）让 4K 形象更清晰柔和。
- `v2.1.0`：全部 4 张新形象壁纸升级为原生 **4K UHD（`3840×2160`）WebP**（经 `realesrgan-x4plus-anime` 4× 超分自 `5376×3024` 缩压，`quality=95`，单张 `272–462 KiB`）。
- `v2.0.0`：全面切换为新版三视图猫猫形象（长春花蓝→紫罗兰→兰花粉渐变发色与深靛紫星空宽袖）；同步微调深浅色板与 `logo.svg`；全部 4 张壁纸经 `realesrgan-x4plus-anime` 4× 超分压制为 `2688×1512` WebP，延续 Home 问候语防遮挡构图。
- `v1.4.1`：移除 `chatColumn` 边线 SVG，恢复全宽无边框的纯净对话背景。
- `v1.4.0`：按实机截图调整 Home 站位避开问候语胶囊；收紧并内移 Chat 右下角猫猫构图。
- `v1.3.0`：扩充 Home 顶部留白并平滑底部渐隐；重绘猫耳版 `logo.svg` 并补充 `README.md`。
- `v1.2.0`：首次引入 `realesrgan-x4plus-anime` 2K WebP 超分壁纸。
- `v1.1.0`：升级为配对猫猫角色插画壁纸。
- `v1.0.0`：初版深浅双模式色板与静态 SVG 壁纸。

## License

Code, theme configurations, and `logo.svg` are released under the [MIT License](LICENSE).
