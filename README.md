# memo+

> **本地优先、隐私优先的安卓笔记与文档扫描 App。**
> 想法像卡片一样随手记下，纸质文件和证件用本机 OCR 扫描，图片里的任何文字都能搜到——全程离线，无需账号，没有遥测。

memo+ 是一款开源安卓应用，把三个成熟的开源项目整合成一个隐私优先的工具：基于 **[MemoFlow](https://github.com/hzc073/memoflow)**（GPL-3.0）的笔记基底，加入离线文档扫描和精美的可分享卡片主题。

<p align="center">
  <img src="./docs/images/auto_tag_demo.png" width="80%" alt="memo+ 离线自动为扫描的证件打标签">
</p>

<p align="center"><sub>扫描纸质文件后 memo+ 自动按类型打标签——离线完成，不上传云端。卡片主题灵感来自锤子便签（设计来自 <a href="https://github.com/zhaoolee/notes">zhaoolee/notes</a>）</sub></p>

---

## 为什么选 memo+

笔记 App 最大的坑是**存得进、搜不到**——尤其是纸质资料：证件、合同、发票、说明书。拍完照就进了黑洞。memo+ 解决三件事：

### 1. 图片里的文字搜不到 → 离线 OCR 全文检索
大多数笔记 App 里，拍成照片的收据和身份证对搜索是不可见的。memo+ 使用 **ML Kit 端侧 OCR**：扫描件在本机识别，**文字直接进入全文索引**，搜一个关键词就能命中图片里的那句话。

> 这是印象笔记的付费功能，这里免费且 **100% 离线**——图片从不离开你的设备。

### 2. 证件档案存进去就乱 → 真正的扫描引擎
照片或导入的图片会经过改编自 **OpenScan** 的文档扫描流程：自动边缘检测 → 透视校正 → 扫描仪色彩滤镜 → 保存为笔记附件，**全程离线**。

- 满页智能判定（本身已经是干净页面时跳过裁剪）
- 批量重扫与页内旋转
- 旋转立即生效（用全新的 widget key 重新加载）

### 3. 笔记不好看、分享很丑 → 精美的可分享卡片
纯文本截图很廉价。memo+ 把笔记渲染成**锤子便签风格的主题纸卡**：

- 多套内置主题（暖白纸感、深夜便签、浅色/深色备忘录…）
- **编辑页和阅读页内直接美化预览**——不用导出就能看到效果
- 一键导出 PNG 分享

> 卡片主题与布局改编自开源实现 **[zhaoolee/notes](https://github.com/zhaoolee/notes)**（锤子便签）。

---

## 功能特性

- 🛡️ **隐私优先、完全离线**——无账号、无遥测，OCR、索引、扫描全在本机完成。
- 🔍 **离线 OCR 全文检索**——任何扫描图片里的文字都能搜到，不需要云端。
- 📸 **文档与证件扫描**——边缘检测、透视校正、色彩滤镜、批量重扫、页内旋转。
- 🏷️ **离线自动分类打标签**——扫描件按 OCR 文本结构（身份证 GB11643 校验和、统一社会信用代码、护照机读区等）自动识别为 15 类常见证件票据并打上标签，按类型即可检索。
- 🎨 **精美的可分享卡片**——多套主题纸卡，一键导出 PNG。
- ✏️ **高频编辑键置顶 + 长按图标快捷菜单**——扫描和 #标签排在工具栏最前；安卓长按桌面图标可直接选「记一笔」或「搜索」。
- ☁️ **同步由你掌控**——可选同步到你自建的 **Memos 服务器**，或**加密 WebDAV 备份**。什么都不发给我们。
- 🌐 **7 种语言**——简体中文、繁體中文、English、日本語、한국어、Deutsch、Português。
- 🌗 **明暗主题**
- 💻 **Flutter / Dart**——现代化跨平台代码库（Android 是正式发布目标，桌面版源码在内）。

---

## 离线自动分类打标签

扫描纸质文档时，memo+ 会自动判断它是什么并打上对应的**类型标签**，无需手动整理，且**全程离线**。识别器（`lib/core/scan_document_kind.dart`）对 OCR 文本做纯模式匹配，无需下载模型、文字不出本机。可选的端侧 AI（`ai_scan_metadata_service.dart`）也能生成标题与标签，但复用**同一套标签词表**——同一张证件无论离线识别还是 AI 识别，都会落到同一个标签下。

目前已能识别 **15 类常见证件票据**：

| 标签（中文） | Tag（英文） | 离线判定依据 |
| --- | --- | --- |
| 护照 | `passport` | 机读区（MRZ）或护照字样 |
| 身份证 | `id-card` | 18 位身份证号通过 **GB 11643 校验和** + 身份证版面特征 |
| 驾照 | `driving-licence` | "机动车驾驶证" / "准驾车型" 字样 |
| 行驶证 | `vehicle-registration` | "行驶证" / "车辆识别代号" 字样 |
| 居住证 | `residence-permit` | "居住证" / "暂住登记" 字样 |
| 通行证 | `travel-permit` | "往来港澳通行证" / "台胞证" 字样 |
| 社保卡 | `social-security` | "社会保障卡" / "医保卡" 字样 |
| 营业执照 | `business-licence` | "营业执照" 字样 **或** 统一社会信用代码 |
| 发票 | `invoice` | "发票" 字样 **或** ≥3 个发票特征（纳税人识别号、价税合计…） |
| 收据 | `receipt` | "收据" / "收款收据" 字样 |
| 小票 | `till-receipt` | "收银" / "结账单" / "谢谢惠顾" 字样 **或** ≥2 个收银特征 |
| 银行卡 | `bank-card` | "银联" / "信用卡" 字样 **或** ≥2 个卡片特征 |
| 登机牌 | `boarding-pass` | "登机牌" / "boarding pass" 字样 |
| 车票 | `ticket` | "火车票" / "高铁" 字样 **或** ≥2 个车票特征 |
| 名片 | `business-card` | 短小且联系信息密集的页面（电话 / 邮箱 / @ / 公司… ≥3 个） |

被识别的页面还会在可读时提取**主体**——持卡人姓名（身份证 / 驾照）、护照机读区里的姓名、或营业执照上的公司名——并写进备忘录标题，例如 `身份证 · 张三`。搜索 `身份证`（或 `id-card`）即可找到该证件。

## 隐私与离线

memo+ 围绕 *local-first*（本地优先）构建：

- 无账号、无注册、无分析、除非你明确开启同步/备份，否则不发起网络请求。
- 所有 OCR 与索引都通过 ML Kit 在本机运行。
- 同步/备份（可选）只连**你自己**的基础设施——你的 Memos 服务器或 WebDAV，不存在 memo+ 云端。

## 下载与更新

从 [Releases](releases) 页面获取最新 APK（Android，arm64）。

应用内「**设置 → 关于 → 检查更新**」会读取本仓库 Releases 里的 `latest.json`，有新版本时提示你。发布时把 `latest.json`（以及各语言副本 `latest.<locale>.json`）和 APK 一起上传为 Release 资产；`releases/latest/download/` 始终指向最新版本。

## 基于开源

| 项目 | 许可证 | 贡献 |
| --- | --- | --- |
| [MemoFlow](https://github.com/hzc073/memoflow) | GPL-3.0 | **应用基底**：记录、标签、合集、回顾——memo+ 是其衍生作品 |
| [OpenScan](https://github.com/ethereal-developers/OpenScan) | BSD-3-Clause | **文档扫描**：边缘检测 / 透视校正 / 色彩滤镜 |
| [zhaoolee/notes](https://github.com/zhaoolee/notes) | Apache-2.0 | **卡片主题与布局**（锤子便签） |
| Google **ML Kit** | — | 端侧 OCR |

完整第三方组件清单（libcaesium、image_gallery_saver、phosphor_flutter、Readability.js…）见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。

## 路线图

- [ ] 覆盖更多文档类型、细化子类别（离线分类器已支持 15 类）
- [ ] 更多离线 OCR 语言模型（与包体积权衡）
- [ ] F-Droid 构建
- [ ] 桌面端（Windows / macOS / Linux）正式发布

## 许可证

memo+ 是 MemoFlow 的衍生作品，依 **GPL-3.0** 发布，见 [LICENSE](./LICENSE)。

再分发须遵守 GPL-3.0：保留上游版权声明、标明修改并提供对应源码。本仓库即对应源码。

---

## English

memo+ is a local-first, privacy-focused note & document scanner for Android. It is derived from [MemoFlow](https://github.com/hzc073/memoflow) (GPL-3.0) and adds offline document scanning (via [OpenScan](https://github.com/ethereal-developers/OpenScan)), on-device OCR full-text search, automatic offline document-type tagging (15 types), and beautiful shareable cards inspired by [zhaoolee/notes](https://github.com/zhaoolee/notes).

No account, no telemetry, no cloud — OCR, indexing and scanning all run on your device. Optional sync goes only to your own Memos server or encrypted WebDAV. Available in 7 languages. Get the latest APK from [Releases](releases); check for updates inside the app via Settings → About. Released under GPL-3.0; this repository is the corresponding source.
