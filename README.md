# Ingress 六轴能力圈

> 导入你的特工数据，即可生成六轴能力圈。当然也可以自定义。支持导出高清图，可当 meme 用，也可往 Biocard 里放。

[English](README_EN.md) · [中文](#快速开始)

**在线使用：** https://cantonres.com/ingress-skills-graph/

## 截图

网页界面（深色主题，Resistance 配色）：

![网页界面](docs/screenshots/overview.png)

导出的高清透明图示例：

| Resistance | Enlightened |
| --- | --- |
| ![Resistance 示例](docs/screenshots/resistance-1800.png) | ![Enlightened 示例](docs/screenshots/enlightened-1800.png) |

## 能做什么

- **粘贴数据**：从 Ingress app 的玩家档案页取得统计数据（复制或导出，不同版本入口不同；表头 + 数值两行，或逐行「字段 数值」）粘进输入框，自动挑出最突出的六项指标，按单人相对刻度画成能力圈。
- **自定义能力**：不想用真实数据？直接填写六项能力名与数值，画一张属于你自己的图。
- **两种阵营配色**：Resistance 蓝 / Enlightened 绿，一键切换，连同徽标与图例一起变。
- **明暗主题**：深色终端风与浅色作战地图风，随你偏好。
- **样式微调**：线宽、填充、徽标、字体、顶点数值等都可以调，方案可保存。
- **高清导出**：透明背景 PNG，2× / 3× / 4× 倍率，最高 3600×3600 像素。

## 快速开始

打开在线地址即可使用，无需安装、无需注册：https://cantonres.com/ingress-skills-graph/

1. 在左侧「Ingress 数据」标签粘贴从 Ingress app 取得（复制或导出）的档案数据，点击「解析数据」；或切到「自定义能力」直接填写六项能力。
2. 需要的话点「自动挑突出项」，或手动调整每根轴的字段、数值与基准。
3. 右侧预览实时更新，选好阵营、主题与样式后点「导出透明 PNG」。
4. 语言按钮（EN / 中）会写入网址，例如 `#en`，可以直接把英文版链接分享给别人。

## 数据从哪里来

在 Ingress app 打开你自己的特工档案页，把时间范围切到 **ALL TIME**，用界面上的复制或导出功能把统计数据取出来（不同版本的入口可能是复制按钮，也可能是导出/分享），再把得到的文本粘进本页输入框。也支持 JSON 对象与逐行「字段 数值」格式。字段名的大小写、空格、括号会被忽略，例如 `Lifetime AP` 与 `lifetime_ap` 等价。

本页的基准参考数据另有所源：全球分布数据来自 [Agent-stats global](https://agent-stats.com/global.php)，勋章阈值来自 [Agent-stats FAQ](https://agent-stats.com/faq)。

## 隐私

所有解析与绘制都在你的浏览器本地完成，**数据不会上传到任何服务器**。保存的方案只存在当前浏览器的 localStorage 里。

## 相关项目

- [Mission Atlas](https://github.com/cantonres/ingress-banner-atlas) — 供本地部署使用的拼图任务筛选、排序工具。
- [GDPR Data Visualizer](https://github.com/cantonres/ingress-gdpr-personal-data-visualizer) — 把自己的 Ingress 数据导出变成地图、热力图与仪表盘，全部本地解析。
- [卡册 · Ingress Cards](https://cantonres.com/canton-ingress-cards/) — Ingress 纸质卡的电子化存档和展示。

## 开发日志

按时间倒序，记录面向用户的功能变化。

| 日期 | 内容 |
| --- | --- |
| 2026-11-24 | 声明弹窗加入相关项目区；页面语言写入 URL hash，可直接分享英文版；项目图标改用各自 favicon；补充 MIT 许可与用户向 README。 |
| 2026-11-24 | 方案保存拆为「Ingress 数据 / 自定义能力」与「纯样式」两套独立状态，保存一边不再让另一边变成「已保存」。 |
| 2026-11-23 | 界面换为 Ingress 战术终端视觉：真实阵营徽标、特工状态条、扫描台预览框、深浅双主题；字号整体调大；手机端触控适配。 |
| 2026-11-23 | 顶栏加入 GitHub 链接与声明弹窗，页脚说明与更新记录移入弹窗；补上六边形 favicon。 |
| 2026-11-21 | 项目上线：粘贴从 Ingress app 取得的档案数据或自定义六轴生成能力圈，透明 PNG 导出（2×/3×/4×）；随后加入中英切换、明暗主题、阵营配色与「样式 DIY」面板。 |
| 2026-11-21 | 方案可命名保存到本地浏览器；方案分为 Ingress / 自定义 / 纯样式三类；六边形内可叠加徽标并调节大小、透明度与颜色。 |

## 声明

本站为爱好者制作的非官方工具，与 Niantic 及 Ingress 官方无关联；Ingress 是 Niantic 的注册商标。徽标归各自权利人所有。
