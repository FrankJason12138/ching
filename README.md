# 易经铜钱占卜 · I Ching Coin Divination

> 基于周易筮法的网页端铜钱占卜工具，使用公开可验证的随机数，结合三维铜钱模型与完整六十四卦卦辞。

[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-5-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![Three.js](https://img.shields.io/badge/Three.js-r128-black.svg)](https://threejs.org/)
[![No Backend](https://img.shields.io/badge/Backend-None-green.svg)]()

---

## ✨ 功能特性

- **公开可验证的随机数** — 取自 NIST Randomness Beacon 2.0（每分钟一个 512 位脉冲，带签名与哈希链，界面给出脉冲序号与核对链接）；熵源含 NIST 基于纠缠光子 Bell 检验的量子随机源。信标连不上时退回浏览器 Crypto API，并在界面上如实标注
- **三维铜钱模型** — 使用 Three.js 加载真实 `.glb` 铜钱模型，闲置时自动旋转
- **铜钱入壳动画** — 起卦时铜钱飞入龟壳、龟壳抖动、铜钱摇出，完整动效还原古法意境
- **完整六十四卦** — 编码严格按照「下卦三爻＋上卦三爻」，无重复无缺漏
- **本卦 ＋ 变卦** — 自动识别老阴（6）、老阳（9）变爻，给出变卦及对应卦辞
- **完整爻辞** — 每卦含卦辞、彖传、六条爻辞，变爻处单独展示
- **纯静态** — 无需服务器，可部署至 Cloudflare Pages / Netlify / GitHub Pages

---

## 📸 预览

>![屏幕截图 2026-02-26 124943](https://github.com/user-attachments/assets/081d44cf-f825-49b2-9116-fb64cd0ab11a)


---

## 🚀 快速开始

### 本地运行

```bash
# 克隆项目
git clone https://github.com/FrankJason12138/ching.git
cd ching

# 启动本地服务器（任选其一）
python -m http.server 8080
# 或
npx serve .

# 访问
open http://localhost:8080
```

> ⚠️ 必须通过 HTTP 服务器打开，直接双击 HTML 文件会导致 GLB 模型加载失败（浏览器跨域限制）。

### 文件结构

```
ching/
├── index.html       # 主文件，含全部逻辑
├── coin.glb         # 开元通宝 3D 铜钱模型（CC BY-NC，已用 gltfpack 减面 + meshopt 压缩）
├── true.webp        # 神龟图片
├── vendor/          # 本地化的 three.min.js / GLTFLoader.js / meshopt_decoder.js
└── README.md
```

---

## 🔮 占卜说明

本项目遵循《周易》传统铜钱起卦法：

| 投掷结果 | 爻值 | 爻象 | 说明 |
|---------|------|------|------|
| 三反（2+2+2）| **6** | ⚋ 老阴 | 阴爻，**变爻**，化为阳 |
| 两反一正（2+2+3）| **7** | ⚊ 少阳 | 阳爻，不变 |
| 一反两正（2+3+3）| **8** | ⚋ 少阴 | 阴爻，不变 |
| 三正（3+3+3）| **9** | ⚊ 老阳 | 阳爻，**变爻**，化为阴 |

- 连续投掷六次，从**初爻（下）**到**上爻（上）**逐爻成卦
- 有变爻则生成**变卦**，结合本卦与变卦综合解读

---

## 🎲 随机数来源

| 顺序 | 来源 | 说明 |
|------|------|------|
| 1 | [NIST Randomness Beacon 2.0](https://beacon.nist.gov/) | 每 60 秒发布一个 512 位随机值，带签名与哈希链，可按脉冲序号逐位复核 |
| 2 | 浏览器 `crypto.getRandomValues` | 信标超时或离线时的兜底，界面会明确标注「本次起卦改用本机随机数」 |

- 页面一打开就在后台取回一池比特（默认 2 个脉冲 ≈ 1024 位 ≈ 56 次摇卦），摇卦时直接取用，不再等网络。请求数刻意压低，避免校园网共用 IP 触发信标限流。
- 每个脉冲只用一次：读取位置记在 `localStorage`，刷新页面会接着上次的位置读，不会重复用同一批比特。
- 请求带真超时（`AbortController`，3 秒）并按 5 次/分钟限速；旧版本里的 `{timeout:3000}` 其实不是合法的 fetch 参数，等于没有超时。
- 界面上会显示本次用的是哪个脉冲，并给出「逐位核对」链接。

**关于「量子纠缠」**：纠缠本身不产生随机性，随机性来自对量子态的测量；纠缠的作用是能做 Bell 检验，从而认证这串随机数没有被动手脚。NIST 信标的熵源包含 NIST 基于纠缠光子 Bell 检验的量子随机源，但与另外的随机源混合后才输出，所以准确说法是「**含量子纠缠来源的公开随机数**」，不是纯纠缠认证随机数。

> 想要纯纠缠认证的随机数，可关注 CURBy-Q（科罗拉多大学，NIST 参与，2025 年 6 月上线）。实测其量子链自 2025-08-22 起停更（最新完成轮次 round 28297），暂不适合作为实时随机源。

---

## ⚡ 性能

- `coin.glb`：**7.9 MB → 208 KB**（22.9 万 → 1.8 万三角面，贴图 1024 → 512，meshopt 压缩）
- `true.png` → `true.webp`：150 KB → 18 KB
- 依赖全部本地化（`vendor/`），不再请求 Google Fonts / cdnjs / jsdelivr——原先首屏要等 Google Fonts，铜钱要等 9 秒后才开始下载
- 模型只下载、解析一次，三个铜钱共享同一份几何体与材质（原先加载 3 次、每帧渲染约 69 万三角面）
- 按需渲染：铜钱停稳或页面隐藏时渲染循环自动停止

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| [Three.js r128](https://threejs.org/)（本地 `vendor/`） | 3D 铜钱渲染 |
| [GLTFLoader](https://threejs.org/docs/#examples/en/loaders/GLTFLoader) + meshoptimizer 解码器（本地 `vendor/`） | 加载 meshopt 压缩的 `.glb` 模型 |
| [NIST Randomness Beacon 2.0](https://beacon.nist.gov/) | 公开可验证随机数（熵源含纠缠光子 Bell 检验量子源） |
| Web Crypto API | 信标不可用时的兜底随机数 |
| CSS Animation | 铜钱飞入/飞出、龟壳抖动动效 |
| 系统宋体族 | 中文字体（不请求 Google Fonts） |

---

## 🌐 部署

本项目为纯静态页面，可一键部署至任意静态托管平台。

### Cloudflare Pages（推荐）

1. Fork 本仓库
2. 前往 [pages.cloudflare.com](https://pages.cloudflare.com) → Create a project → Connect to Git
3. 选择本仓库，构建设置全部留空
4. 部署完成，获得 `xxx.pages.dev` 域名

### Netlify 拖拽部署

1. 前往 [app.netlify.com/drop](https://app.netlify.com/drop)
2. 将项目文件夹直接拖入页面
3. 30 秒内上线

---

## 📜 六十四卦编码规则

卦象键值采用六位二进制字符串，规则如下：

```
键 = 下卦（初爻~三爻）+ 上卦（四爻~上爻）
1 = 阳爻，0 = 阴爻，从初爻（index 0）到上爻（index 5）

八卦二进制（初爻→三爻）：
乾 ☰ = 111    兑 ☱ = 110
离 ☲ = 101    震 ☳ = 100
巽 ☴ = 011    坎 ☵ = 010
艮 ☶ = 001    坤 ☷ = 000

示例：
屯卦（震下坎上）= 100 + 010 = "100010"
既济（离下坎上）= 101 + 010 = "101010"
```

---

## 🙏 致谢

- **铜钱模型** — [Kai Yuan Tong Bao Coin](https://sketchfab.com/3d-models/kai-yuan-tong-bao-coin-42339c0566c8457bac53bdefb889ec41) by Emily Lankiewicz，授权协议：[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- **卦辞来源** — 《周易》原文，公共领域

---

## 📄 许可证

本项目代码以 [MIT License](LICENSE) 开源。

> ⚠️ 注意：项目中包含的 `coin.glb` 模型授权协议为 **CC BY-NC 4.0**（署名-非商业性使用），商业使用请自行替换模型。

---

<div align="center">

**☰ ☱ ☲ ☳ ☴ ☵ ☶ ☷**

*天行健，君子以自强不息*

</div>
