# 项目专属 AI 视频生产工作流与参考模板库（总入口）

> 状态：现行规范与可选参考模板 · 版本：4.1 · 更新日期：2026-12-07
> 定位：**以内容驱动自主创作** -- Agent 根据每个选题的本质、受众和表达目的，自由构思和选择最贴切的表现手法、视觉风格与专属动画；`workflows/templates/` 下的复刻风格、组件与分镜蓝本定位为**高质量参考词库与提效底座（绝非创作天花板或必选白名单）**，合适时直接复用或混搭，不合适时自由原创。

---

## 1. 目录导航

| 文件 / 目录 | 职责说明 | 何时读取或调用 |
| --- | --- | --- |
| `workflows/wechat-channels-video.md` | **主流程规范（v4.1）**：先文案人工确认 + AI 生成味体检优化、双画幅选型、纯净画面红线（零无关杂字）、视频号 3:4 主页 + 4:3 分享双封面、读图自检三道门禁与 11 项发布填表规范 | 每次启动新视频选题与发布前必读 |
| `workflows/expressive-techniques.md` | **创作与表现手法词典**：三大对标风格速查、12 种可复用视觉表现手法、6 类内容目的语义搭配与声场呼吸律 | 阶段 2 写 `story.json` 与分镜设计时查阅 |
| `workflows/templates/theme-tokens.ts` | **三大复刻风格 Design Tokens**：`STYLE_EDITORIAL`、`STYLE_DOSSIER`、`STYLE_CYBER_MG` 精确色值、字体栈与 9:16/16:9 安全区 | 阶段 4 搭建 Remotion 工程时直接复用 |
| `workflows/templates/ExpressiveKit.tsx` | **基础表现手法组件库**：黑箱 3D 翻门、激光扫光终端、票券撕裂、调查档案头、荧光笔、正片叠底红章、等距 3D 玻璃拆层、数字飙升 | 阶段 4 按需选用或魔改 |
| `workflows/templates/CinemaKit.tsx` | **v4.0 立体材质与 Match Cut 组件库**：`SafeStageRig`（防截断舞台）、`MatchCutOrbMorph`（跨幕匹配剪辑变形）、`MachinedRotaryDial`（72 齿工业金属旋钮）、`ThemeAdaptiveBrandOutro`（亮/暗自适应品牌落版） | 阶段 4 制作电影级连续转场与高质感工业物件时按需选用 |
| `workflows/templates/presets/*.story.json` | **三套开箱即用分镜脚本蓝本**：`editorial-mechanism`、`case-dossier`、`cyber-mg-tutorial` | 阶段 2 参考起稿（非必选） |
| `workflows/templates/scripts/audio_engine.py` | **参数化三层音频引擎**：显式 TTS + 真实词级对齐 + 9 类程序化无版权 UI 拟音 + 克制环境底乐（`--workdir`） | 阶段 3 一键生成 `props.json`、`master-audio.wav` 与 `subtitles.srt` |
| `workflows/templates/scripts/render_gate.mjs` | **v4.0 全周期多段抽帧与门禁渲染器**：自动抽检封面 + 第 0 帧 + 每幕初段（16%）/尾段（86%）+ 跨幕交界帧（`--workdir --mode preview/frames`） | 阶段 5 抽帧验收与阶段 6 全量帧导出 |
| `workflows/templates/scripts/finalize_mux.py` | **参数化门禁 C 封装校验器**：校验 `source_sha256`、`ffmpeg` 防压糊封装、`ffprobe` + `volumedetect` + 终片解码验帧（`--workdir`） | 阶段 6 封装终片并生成 `delivery-report.json` |

---

## 2. 自主导演与创作决策三档机制（模板是参考，不是牢笼）

面对任何新选题，Agent 必须先问**「这个主题最本质的视觉隐喻和情绪气质是什么？」**，结合六类内容表达目的（`introduction / explanation / analysis / viewpoint / advice / tutorial`）与受众特征，在以下三档中**自主自由决策**（严禁按关键词正则硬路由或机械套壳）：

1. **`original_creation` · 主题原生自由原创（默认拥有完全自由度）**：当主题具备独特的物理场景、数据形态、叙事氛围或专业领域气质（例如金融博弈、硬件结构、算法推演、故事化观点、极简手绘、3D 空间演示），Agent 自由设计专属色板、排版、SVG / Canvas / Three.js / TSX 原画与全新表现手法（标记 `style: "custom:<名称>"`、`technique: "custom:<手法>"`）。
2. **`hybrid_remix` · 跨风格灵感混搭与再创作**：以最契合主题的自定视觉底座为主，按幕局部吸收参考库里的有效手法（如用杂志暖白底色讲观点、局部借用等距 3D 玻璃分层拆架构、局部用红章盖掉误区，同时为关键幕原创专属机制动画）。
3. **`template_reuse` · 直接选用参考风格提效**：当选题本身高度契合某一参考风格（如科技深度科普契合 `editorial-mechanism`、求职避坑清单契合 `case-dossier`、开源硬核片头契合 `cyber-mg-tutorial`），直接复用对应 Token 与组件快速出片。

### 附：三套现成参考风格（按需选用，非强制）

- **`editorial-mechanism`（参考 `stormzhang` 杂志机制风）**：暖米白纸底 + 墨黑衬线 + 单朱红高亮 + 深墨青呼吸幕 + 物理因果小剧场。
- **`case-dossier`（参考 `@前端面试通` 调查档案风）**：档案纸底 + `CASE #001` 证据卡 + 荧光黄笔触 + 红色删除线与正片叠底圆章。
- **`cyber-mg-tutorial`（参考 `@SD-官方教程` 深蓝高燃 MG 风）**：深海蓝光效 + 动态数字飙升 + 等距 3D 透视玻璃分层 + 故障回放切录屏。

---

## 3. 新选题 4 步快速开工命令

新项目产物统一放在 `.tmp/<task-slug>/`（不入 Git）：

```powershell
# 1) 拷贝对应风格分镜蓝本至 .tmp/<task-slug>/story.json 并完成一手核查与脚本确认（卡点 1）
# 2) 合成三层同步主音轨（人声 + 拟音 + 环境底乐）并产出 props.json 与字幕
.venv\Scripts\python.exe workflows\templates\scripts\audio_engine.py --workdir .tmp\<task-slug>

# 3) 基于 workflows/templates/theme-tokens.ts 与 ExpressiveKit.tsx 搭建工程，通过 tsc 与逐幕读图验收后写入 review.json

# 4) 导出帧序列并通过门禁 C 封装最终 1080p MP4 与交付报告
.venv\Scripts\python.exe workflows\templates\scripts\finalize_mux.py --workdir .tmp\<task-slug> --out-name <task-slug>-1080p.mp4
```

> **红线提示**：保持真实来源核查与显式语音引擎标注（绝不静默替换音色或编造事实）；涉及公开发布、勾选 AI 生成标识与点击「发表」前，必须完成人工完整观看试听与最终确认。
