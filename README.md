# 青甘大环线 · Model 3 团队路书（WeChat 网页版）

Mobile-first 单页静态网站，针对微信内嵌浏览器与团队成员旅途中阅读优化。

## 项目结构

```
qinggan-report/
├── index.html        # 单文件，所有 CSS/JS 内联（约 68 KB）
├── assets/
│   ├── hero-bg.jpg          # Hero 背景模糊图（36 KB）
│   ├── dashboard.jpg        # 仪表 8131 km / 148.3 Wh/km 截图（60 KB）
│   └── route-poster.jpg     # 9 日越野路线参考海报（150 KB）
└── README.md
```

总体积 ≈ 324 KB，移动 4G 首屏约 1 秒可完。

## 内容章节

1. **Hero 概览** — 8131 / 3716 / 148.3 Wh/km 三连标
2. **推荐路线** — 10 天 9 晚总览 + 主动弱化的硬派点位
3. **景点速查表** — 14 个景点的建议停留与最佳时段
4. **每日行程卡** — D1–D10 可折叠，含路线 / 景点时长 / 补能 / 取舍
5. **充电与高德实时复核** — KPI、风险条、官方站点、每日搜索词、铁律六条
6. **天气附录** — 7 城逐日页面可见信息（可折叠）
7. **西宁采购清单** — 高原 / 防晒 / 车用 / 补能 / 食物 / 证件
8. **48 小时复核清单** — 6 大类，逐项核对
9. **应急 / 备选方案** — 6 个触发条件 + 立即切换动作
10. **参考来源** — 景区、充电、天气、安全 / 政策 链接

## 技术栈

* **零依赖**：纯 HTML/CSS/JS 单文件，不打包、不编译。
* **字体**：Google Fonts 加载 Noto Sans SC + Noto Serif SC + JetBrains Mono；系统字体 fallback。
* **响应式**：mobile-first，375–430 px 主目标；max-width 760 px 桌面同样美观。
* **交互**：sticky 顶栏 + 横向 chip 快导航 + IntersectionObserver 高亮当前节；右抽屉目录；`<details>` 原生折叠卡片；底部双按钮（返回顶部 / 每日卡片）。
* **可访问性**：WCAG AA 对比、`aria-label`、`prefers-reduced-motion` 自动尊重（无强制动画）、表格 sticky thead。
* **WeChat 适配**：使用 viewport-fit=cover、format-detection 关闭手机号识别、纯 anchor 跳转无 hash 路由、无 localStorage / 无登录 / 无外部认证。

## 设计语言

* 配色：盐湖青 `#0E5860` + 丹霞赭 `#A24A1F` + 沙漠米 `#F4F1EA`，从青甘地貌反推。
* 字体：标题 Noto Serif SC（厚重端正），正文 Noto Sans SC，数字 JetBrains Mono（tabular-nums）。
* 风险三色：低 = 绿、中 = 金、高 = 赭红；D7 用赭色编号块自动标记。

## 数据原则

> 本路书**不伪造静态坐标**。高德使用 GCJ-02，且充电站入口、状态、空闲桩和价格随时变化。所有充电站状态以「**高德实时复核**」为最终依据。

## 本地运行

```bash
cd /home/user/workspace/qinggan-report
python3 -m http.server 5050
# 浏览器打开 http://localhost:5050
```

不需要 npm install 或构建步骤。

## 部署

由于是纯静态站，可用 `deploy_website` 直接发布私有预览：

```python
deploy_website(
    project_path="/home/user/workspace/qinggan-report",
    site_name="青甘大环线 · Model 3 团队路书",
    entry_point="index.html"
)
```

## 已知限制 / Caveats

1. **图片版权**：`route-poster.jpg`、`dashboard.jpg` 派生自小红书原帖截图，仅做内部团队参考用途。如需公开发布请替换为自拍图或获得授权。
2. **天气快照**：附录是 5 月 4–5 日抓取信息，出发前 48 小时必须用中国天气网 / 高德天气复核，页面已在 hero 与策略卡都显著标注。
3. **充电站**：仅列已能在 Tesla / 蔚来官方地图 / 公开报道中确认的站点；大柴旦走"第三方公共快充 + 高德实时复核"路径，未给出虚假坐标。
4. **WeChat 内嵌浏览器**：iOS/Android 均无 hash 路由，首屏可正常渲染；自定义字体首次加载时可能闪一下系统字体（已设 fallback）。
5. **离线**：当前依赖 Google Fonts 在线加载；如果团队需要在飞行模式下查阅，可把字体下载到 `assets/fonts/` 并替换 `<link>` 为本地 `@font-face`。

## 维护

直接编辑 `index.html`。所有节都用 `id` 命名（`hero`、`route`、`days`、`day-1`…`day-10`、`charge`、`weather`、`packing`、`checklist`、`backup`、`sources`），快导航 chip 与抽屉目录会自动跟随。
# qinggan-loop-guide
