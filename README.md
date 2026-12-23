# 拾光台 · 极简桌面时钟

> 本仓库是「拾光台 · 极简桌面时钟」的 **Qoder Sites 站点** 部署产物（静站点文件副本），用于归档与 GitHub 托管。
>
> 如果这个项目对你有帮助，欢迎在右上角点个 **Star** 支持一下，也欢迎分享给有需要的朋友。你的每一个 Star 都是持续更新的动力，谢谢！

[![Qoder Site](https://img.shields.io/badge/Qoder%20Site-lcd--desk--clock-6f4e37)](https://lcd-desk-clock-k9lxk79ifdm.qoder.zone)

- **线上站点（Qoder Sites）**：<https://lcd-desk-clock-k9lxk79ifdm.qoder.zone>
- **类型**：单文件静态 HTML + PWA（可离线使用）
- **用途**：给闲置设备（旧手机、平板、副屏）准备的常亮 LCD 桌面时钟

## 功能

- 左侧：固定大时钟 + 固定天气卡片
- 右侧组件区：农历、黄历、待办、倒数日、番茄钟、喝水、网络、电池、AI 用量等
- 轮播模式：按屏幕高度自动分页，一键进入屏幕保护式轮播
- 响应式：宽屏铺满、平板自适应、手机竖屏三段式布局、手机横屏迷你卡片
- 离线优先：Service Worker 缓存应用外壳，时钟、农历、待办、番茄钟均为本地计算，断网仍可打开
- 设置里可切换亮色 / 暗色、背景图、组件开关等，数据保存在浏览器 `localStorage`

## 文件结构

```
.
├── index.html                # 主页面（样式、脚本、农历库全部内嵌）
├── manifest.webmanifest      # PWA 清单
├── sw.js                     # Service Worker（离线缓存）
├── assets/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
├── carousel-page1.png        # 站点预览图
└── README.md
```

## 本地运行

不需要构建，直接起一个静态服务器即可：

```bash
python -m http.server 8080
# 浏览器打开 http://localhost:8080/
```

也可以在浏览器菜单里选择「安装应用 / 添加到主屏幕」以 PWA 形式安装。

## 说明

- 本仓库取自 Qoder Sites 线上部署目录，未收录 Qoder Sites 的平台描述文件（`.极简桌面时钟.qoder.site`）与重复的 `dist/` 副本。
- 单文件离线版（`极简桌面时钟-单文件版.html`）及完整工程保留在原本地工作区。
- 「AI 用量」面板由浏览器直接调用各平台接口，受浏览器跨域（CORS）限制，公开静态部署下该面板可能不可用。
- 本仓库未附带开源许可证，个人作品，转载请注明出处。
