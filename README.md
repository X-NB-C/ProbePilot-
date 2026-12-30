<p align="center">
  <img src="assets/probepilot-hero.jpg" width="100%" alt="ProbePilot 智测领航。让不会玩电子的人，拿到一块电路板，也能测得懂、控得动、修得好。">
</p>

<p align="center">
  <b><a href="https://github.com/X-NB-C/ProbePilot-/releases/download/v0.5.1/ProbePilot-v0.5.1-win64.zip">下载 Windows 64 位绿色版 · v0.5.1</a></b>　 · 　<a href="releases/v0.5.1/notes.md">v0.5.1 更新说明</a>　 · 　<a href="releases/probepilot-bridge.eext">EDA 扩展</a>　 · 　<a href="#版本迭代记录">版本记录</a>　 · 　<a href="https://github.com/X-NB-C/ProbePilot-/issues">反馈问题</a>
</p>

# ProbePilot 智测领航

> **你负责拿稳表笔，剩下的交给 AI —— 让不会玩电子的人，拿到一块电路板，也能测得懂、控得动、修得好。**

**刚焊好一块板子，不知道第一笔测哪里、测出异常下一步查什么？** 在 ProbePilot 里打开嘉立创 EDA 工程，AI 会先读懂电路拓扑和桌上的真实仪器，排出安全调试顺序，把红黑表笔位置直接标在 2D/3D 焊盘上；一旦测出欠压、短路或纹波异常，自动暂停无关步骤并带你逐层定位原因。

本项目面向 **嘉立创 EDA AI Agent 赛道**，本仓库持续发布 Windows 绿色免安装公测包、功能演示与可选 EDA 扩展，完整源码计划在终评阶段统一开源。

---

## 开发预览 · 从芯片手册查到板上引脚

> **当前下载版仍为 v0.5.1。** 以下功能正在开发版验证，尚未打入公测包。截图来自实际工作台，手册、寄存器读数和波形均为测试数据。

**「LED1 没亮，程序到底有没有把 PC13 拉低？」** 先看工程网表中 LED 的有效电平，再比较 GPIO 的输出锁存值和引脚采样值。图中的 LED1 低电平有效，两个值都是 1，说明采样时引脚处于高电平。仅凭这一次读数，还不能断定 LED 损坏。

![开发预览，STM32 工程中的 PCB、示波器与 PC13 寄存器快照并排显示](assets/preview-stm32-registers.png)

| 要查什么 | 在开发版里怎么查 |
| --- | --- |
| 手册里哪一页讲这个引脚？ | 在 AI 助手里打开本机目录或 PDF，从「手册导读」按主题定位原文。可按型号保存本机副本，换工程后再选择引用。 |
| 这次读到的值说明什么？ | 选择「AI 分析快照」，先预览摘要，再发送给模型。分析使用选定的读数，不会重新采集或写入硬件。 |
| 引脚真的改变了吗？ | 首份档案覆盖 STM32F103C8T6 的 7 个关键寄存器。仅对符合条件的 PC13 指示灯开放单次操作，经独立确认后写入并回读。是否实际发光仍需观察。 |

<details>
<summary>查看手册导读截图与验证范围</summary>

![手册导读按主题列出原文摘录和页码，区分工作条件与绝对最大额定值](assets/preview-chip-guide.png)

工作台在本机检索资料。发送问题时，选定模型会收到相关摘录、文件名和页码。手册内容和自填型号标签不能授权硬件写入。

开发版已通过 **126 项自动化测试** 和 Chrome 工作台流程检查。寄存器读写使用模拟调试器验证，真实 STM32 板卡联调仍待完成。[查看开发记录](CHANGELOG.md#开发中)

</details>

---

## v0.5.1 当前公测版 · Tektronix TBS1000C 系列与 12 大模型升级

**[v0.5.1 已发布](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.5.1)** · [完整更新说明](releases/v0.5.1/notes.md) · [SHA-256 校验文件](https://github.com/X-NB-C/ProbePilot-/releases/download/v0.5.1/ProbePilot-v0.5.1-win64.zip.sha256)

- **Tektronix TBS1000C 全系原生适配（双通道实机验收）**：兼容 `TBS1052C / 1072C / 1102C / 1202C`（自动收缩为 `CH1/CH2`）与 `TBS2000B` 全系；内置系统 VISA + WinUSB（`pyvisa-py` + `libusb`）双后端免重装驱动；针对 TBS1000C 固件改用原生 8-bit 传输避免负值翻转；默认按示波器真实 8 格 `V/div` 量程 1:1 同屏渲染，并新增 **`⊞ 同屏` / `🔍 放大`** 一键切换。
- **12 大模型全协议升级 & 模型配置内置 AI 助手**：全量更新 DeepSeek / 通义 / 智谱 GLM-5.4 / Kimi K3.2 / 豆包 / MiniMax / 混元 / Gemini / Claude / OpenAI / Ollama / 自定义端点至最新模型 ID；补齐 Gemini & Claude 真 SSE 流式、参数自动降级重试、在线 `/models` 拉取与一键批量测通；将「⚙ 模型配置」整合进 AI 助手第 3 标签页并内置 11 家官方正版 SVG Logo。
- **绿色包精简加速**：体积从 `54.7 MB` 精简至 **`22.7 MB`**，全仓 **89 项自动化测试**通过。

---

## v0.5.0 核心能力 · AI 自主调试模式

按 `Ctrl + I` 打开右侧 **AI 助手**，顶部切换 **`[ 自由对话 | ✦ 自主调试 ]`**。底层采用 **方案 C（确定性状态机 + AI 混合决策）**：AI 负责理解电路、制定计划与推理排查，程序负责权限边界（L0–L4）、测点校验、仪器采集与证据留存。

| 自主规划 + 「为什么测这里？」五维教学卡片 | 3.3V 欠压自动分支 + 定性故障假设（零虚构概率） |
| :---: | :---: |
| ![LDO Rev C 3D 表笔引导与自主调试启动和为什么测这里五维卡片](assets/ui05-autonomy-why.png) | ![3.3V 欠压触发动态排查分支与定性故障假设表](assets/ui05-autonomy-branch.png) |
| 自动识别功能模块与 UT61E+ / TBS2104B 能力；每个测点可展开测试目的、电路作用、预期依据、关联器件与计划影响。 | 检测到 3.3V 异常掉压时，自动暂停下游测试、动态插入针对性排查、高亮关联器件并更新定性故障假设表。 |

![示波器探头切换、条件复核与发热中途安全暂停 PAUSED](assets/ui05-autonomy-safety.png)

*以上截图基于 UI 03 工作台与内置 LDO Rev C 演示数据，图中的演练读数与判定仅供功能展示。*

### 为什么这套自主调试更靠谱？

| 核心机制 | 解决的真实痛点 |
| :--- | :--- |
| **四态诚实判定** | 严格区分 **🟢 通过 · 🔴 异常 · 🟡 待复核 · ⚪ 未验证**。例如示波器还在 DC 耦合时测纹波，软件判定「待复核」并提示改 AC 20MHz 重采，绝不误判为电路故障；未接示波器则标「未验证」，绝不编造读数。 |
| **中途自然语言安全干预** | 调试过程中随时输入「先别测纹波了，U1 发热比较严重」，系统立即安全暂停（`PAUSED`），明确提示“仅停止软件操作，硬件断电仍需人工核对”，并优先插入断电冷测与焊点核查。 |
| **L0–L4 权限护栏 + 计划版本一致** | 后端统一维护测试计划版本号与校验，拦截大模型幻觉焊盘与越界硬件写入；示波器中途断开进入 `DEVICE_LOST` 保留既有证据，重连需核验身份与条件后才恢复。 |
| **四级自主度 + 三层本地 SQLite 记忆** | 支持**新手引导 / 协同调试 / 自主调试 / 自动化预留**四档切换；支持任务中断续测、跨会话工程历史（仅记录用户显式填写的维修动作）与用户确认入库的故障案例检索。 |
| **一键生成可追溯工程报告** | 自动将测点实测台账、万用表/示波器快照、动态排查步骤与故障假设演变整合进离线 **HTML / PDF / Markdown** 首板报告。 |

---

## 核心能力全景

### 1. 一句话让 AI 操控真实电路板（MCU IO 直控）
连接支持的调试器（如 ST-Link / J-Link / CMSIS-DAP）后，无需先搭 Keil 或手写代码，直接告诉 AI：

> 找到板载 LED 连的引脚，让它每隔半秒翻转一次。

ProbePilot 根据网表定位 GPIO 与有效电平，通过 SWD 直接控制引脚或生成轻量裸机固件；异常不亮时可沿着引脚、限流电阻与外设逐点排查。

### 2. AI 自主操控嘉立创 EDA
在嘉立创 EDA 专业版打开工程后，可直接在对话中查官方 CLI 文档、写脚本、做只读工艺体检或在副本中修改丝印与布局：

> 检查电源区域的盘中孔和悬空走线，按风险排序，先列出相关位号和修改建议。

### 3. UI 03 三栏工作台 · 真机仪表联动
宽屏下 **PCB 2D/3D 板图、实时仪表、AI 助手**三栏同屏联动，支持深色钛灰 / 浅色陶瓷双主题、字体缩放与独立弹窗：

| 第一步 · UT61E+ 万用表直读 | 第二步 · 泰克 TBS2104B 实时波形 |
| :---: | :---: |
| ![助手读取 UT61E+ 并显示测量快照](assets/ui03-meter.png) | ![助手抓取 TBS2104B 的 CH1 波形并显示测量快照](assets/ui03-scope.png) |
| 选「输出电压」定位 TP1 / TP2，一键读取 UT61E+ 模式、单位与数值，自动拦截表笔反接与短路。 | 选「3V3 纹波检测」支持 CH1–CH4 连续波形预览、暂停锁定与耦合/带宽核验。 |

<details>
<summary>查看含仪表快照与自主调试记录的工程报告预览</summary>

![报告预览展示测点台账与仪表快照，支持 Markdown、HTML 与打印 PDF](assets/ui03-report.png)

</details>

---

## 快速上手（3 分钟体验，无需硬件）

1. 下载并完整解压 **[ProbePilot-v0.5.1-win64.zip](https://github.com/X-NB-C/ProbePilot-/releases/download/v0.5.1/ProbePilot-v0.5.1-win64.zip)**（保留 `_internal`、`cases`、`hardware`、`extension` 目录），双击 **`ProbePilot.exe`**。
2. 点击顶部 **`演示案例`** → 选择 **`无 MCU 精密 LDO 电源板（Rev C）`**，在 2D/3D 视图中点击不同测点观察表笔自动落位。
3. 点击右上角 **`AI 助手`** → 切到 **`✦ 自主调试`** → 点击 **`✦ 开始自主调试`**：
   - 点 **`为什么测这里？`** 查看新手五维原理卡片；
   - 点底部 **`故障演练`** 的 **`欠压1.8V`** / **`DC耦合复核`**，或输入 **`U1 发热比较严重`**，零风险体验动态排查分支与安全暂停；
   - 点击 **`查看报告`** 一键预览/导出离线首板报告。

> **接入真实实验台**：插上 **UT61E+**（USB-HID 免驱）或 **Tektronix TBS1000C / TBS2000B 示波器**（兼容 NI-VISA 与 WinUSB 双驱动），在 AI 助手「⚙ 模型配置」中填入 DeepSeek / 通义千问 / 智谱 / Kimi / Gemini / Claude / OpenAI / 本地 Ollama 密钥即可真机联调。密钥与调试记忆保存在 `%APPDATA%\ProbePilot\`，绝不写入工程目录。

### 两种工作台模式（按 `Alt + C` 切换）
- **画布模式**：打开本地 `.epro2` / `.eprj3` / `.pdf` 即可自动渲染 2D/3D PCB 视图与表笔位置。
- **伴随模式**：已在嘉立创 EDA 打开工程时，精简面板紧贴 EDA 侧边，点击测试步骤自动推镜定位焊盘（可选安装 [probepilot-bridge.eext](releases/probepilot-bridge.eext) 获得毫秒级双向同步）。

---

## 你想解决的问题 → ProbePilot 怎么帮

| 调试痛点 | ProbePilot 能力 |
| :--- | :--- |
| 表笔应该落哪两个焊盘？ | 解析网表与焊盘坐标，在 2D/3D 视图和嘉立创 EDA 画布上双圈高亮红/黑表笔。 |
| 电压掉压或纹波偏大怎么查？ | 自主调试状态机先校测量条件，确认异常后自动暂停下游并插入针对性排查与定性假设。 |
| 调到一半芯片发烫怎么办？ | 输入发热反馈立即触发安全暂停与断电冷测流程，明确区分软件停止与物理断电。 |
| 想测 MCU 引脚却懒得建工程？ | SWD 免固件直控 GPIO 或本地生成轻量 HEX 固件验证外设链路。 |
| BOM 器件缺货或换料费太高？ | 检索现货库存、参考价与数据手册，按封装/耐压/电流硬约束筛选安全平替。 |
| 维修后下次打开忘了测到哪？ | 三层本地 SQLite 记忆保存任务快照、用户记录的维修动作与确认过的故障案例。 |

<details>
<summary><b>内置模型接入预设（10+ 厂商 + 本地 Ollama）</b></summary>

| 接入方式 | 支持厂商 |
| :--- | :--- |
| OpenAI 兼容接口 | DeepSeek、通义千问、智谱、Kimi、豆包、MiniMax、腾讯混元、OpenAI |
| 原生接口 | Google Gemini、Anthropic Claude |
| 本地离线推理 | Ollama（无需外网与云端密钥） |

未配置任何大模型密钥时，本地确定性规则引擎与自主调试状态机仍可完整运行。

</details>

<details>
<summary><b>查看历史视频演示</b></summary>

[90 秒产品演示](releases/ProbePilot-90s.mp4) · [中文字幕](releases/ProbePilot-90s.srt)

![反接、纹波超限及调试报告的离线示例](assets/orange-replay.gif)

</details>

---

## 版本迭代记录

| 日期 | 版本 | 主要变化 |
| --- | --- | --- |
| 2026-12-25 | **[v0.5.1](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.5.1) · 当前公测版** | **TBS1000C 全系示波器实机适配 & 12 大模型升级**：VISA + WinUSB 双后端、原生 8-bit 修正固件字节序、真实 8 格 `V/div` 同屏量程与「同屏/放大」切换；12 厂商最新模型 ID、Gemini/Claude 真 SSE、在线拉模型、AI 助手内置模型配置与官方 SVG 图标（89/89 测试通过，包体精简至 22.7 MB）。 |
| 2026-12-24 | **[v0.5.0](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.5.0)** | **AI 自主调试模式（方案 C）**：电路拓扑分析、四态证据台账、定性故障假设、异常动态分支、「为什么测这里？」、中途安全干预、四级自主度、三层 SQLite 记忆库与 9 大验收场景（78/78 测试通过）。 |
| 2026-12-23 | **[v0.4.3](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.3)** | UI 03 三栏工作台、AI 操作仪器、TBS2104B 实时波形、报告快照和 LDO Rev C。 |
| 2026-12-21 | **[v0.4.2](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.2)** | 新启动页和工作台，顶部切换测试步骤，集中显示读数与趋势。 |
| 2026-12-18 | **[v0.4.1](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.1)** | 万用表与示波器探头随步骤切换，自动发现关键信号，一键导出首板报告。 |
| 2026-12-18 | **v0.4.0** | 自主 EDA Agent 内核（查文档/执行脚本/视觉自检）、深浅双主题与字体缩放、图片转丝印。 |
| 2026-12-17 | **v0.3.0** | PCB 分级审查、DRC 熔断保护、丝印绘制与设计规范查询。 |
| 2026-12-15 | **v0.2.0** | 伴随模式、EDA 扩展桥、免 Keil 裸机固件编烧、立创现货平替、流式 AI 对话。 |
| 2026-12-12 | **v0.1.0** | 首个桌面原型，支持工程解析、测试计划、UT61E+ 读数和 SWD 引脚控制。 |

[完整更新日志](CHANGELOG.md) · [历史发行包](https://github.com/X-NB-C/ProbePilot-/releases)

提交 [Issue](https://github.com/X-NB-C/ProbePilot-/issues) 时请附上版本、板卡型号、操作步骤和脱敏截图，勿上传密钥或未授权工程。

---

## 交流与演示

欢迎抖音搜索 **`75585365048`** 或扫码关注 **「X的AI硬件怪物房」**，也欢迎在 GitHub [Issues](https://github.com/X-NB-C/ProbePilot-/issues) 提需求与反馈建议：

<p align="center">
  <img src="assets/douyin_qr.jpg" alt="抖音扫码关注 X的AI硬件怪物房（抖音号：75585365048）" width="240" />
  <br />
  <strong>🎵 抖音号：<code>75585365048</code>（X的AI硬件怪物房）</strong>
</p>

---

## 致谢与参考

* **嘉立创EDA专业版官方 CLI API 与文档**：感谢嘉立创EDA团队开放 `lceda-pro` CLI 与 `cli-for-ai` 自动化体系，使桌面自主硬件 Agent 得以与原生工程深度联动。
* **PCB 工程审板与画图规范思路参考**：ProbePilot 辅助扩展中的只读工程体检分级（P0/P1/P2）、盘中孔/悬空死端等工艺核查维度、DRC 拥堵 2 次熔断及按需领域规范查询等工程思路，参考并受益于社区作者 `staystrongluo-eng` 的开源项目 [`staystrongluo-eng/lceda-layout-skill`](https://github.com/staystrongluo-eng/lceda-layout-skill)。该部分为 ProbePilot 整体功能中的轻量辅助模块，相关在线实时检测与 CLI 交互代码均由 ProbePilot 独立重新设计实现。

---

## License

MIT License
