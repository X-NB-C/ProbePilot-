<p align="center">
  <img src="assets/probepilot-hero.jpg" width="100%" alt="ProbePilot 智测领航。让不会玩电子的人，拿到一块电路板，也能测得懂、控得动、修得好。">
</p>

<p align="center">
  <b><a href="https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.3/ProbePilot-v0.4.3-win64.zip">下载 Windows 公测版 · v0.4.3</a></b>　 · 　<a href="releases/v0.4.3/notes.md">新版说明</a>　 · 　<a href="releases/probepilot-bridge.eext">EDA 扩展</a>　 · 　<a href="#版本迭代记录">版本迭代记录</a>　 · 　<a href="https://github.com/X-NB-C/ProbePilot-/issues">反馈问题</a>
</p>

# ProbePilot 智测领航

> **让不会玩电子的人，拿到一块电路板，也能测得懂、控得动、修得好。**

**刚拿到一块电路板，第一笔测哪里？** 在 ProbePilot 里打开嘉立创 EDA 工程，选中一条电源轨，就能看见红黑表笔该落在哪两个焊盘。读数偏离预期时，AI 可以沿着网表列出下一步要检查的器件。

这是嘉立创 EDA AI Agent 赛道的桌面调试工具。这里提供 Windows 公测包、操作演示和可选扩展，完整源码计划在终评阶段公开。

**[v0.4.3 已发布](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.3)**　按 Ctrl + I 打开 AI 助手，在同一张工作台上定位测点、看波形、读万用表，并把确认过的仪表快照写入报告。[更新说明](releases/v0.4.3/notes.md) · [SHA-256 校验文件](https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.3/ProbePilot-v0.4.3-win64.zip.sha256)

![UI 03 工作台，左侧定位 Rev C 电源板测点，中间显示 CH1 波形，右侧打开 AI 助手](assets/ui03-workbench.png)

*v0.4.3 界面使用测试数据。图中的仪表连接状态、读数和判定仅供演示。*

## 一句话让 AI 操控真实电路板

**无代码控制 MCU IO 和外设。** 连接支持的调试器后，试着告诉 AI：

> 找到板载 LED 连的引脚，让它每隔半秒翻转一次。

ProbePilot 根据网表查找 LED 对应的 GPIO 和有效电平，通过 SWD 控制引脚。灯没亮时，可以沿着引脚、限流电阻和 LED 逐点检查。实际可用的外设取决于芯片和调试器。离线演示只显示预期效果。

## AI 自主操控嘉立创 EDA

**查文档、写脚本、审板、改图与丝印。** 在嘉立创 EDA 专业版打开工程后，可以从一次只读审查开始：

> 检查电源区域的盘中孔和悬空走线，按风险排序，先列出相关位号和修改建议。

AI 可查询本机 CLI 接口文档，编写并执行脚本，检查画布上的器件和走线。需要改图时，建议先在工程副本中调整原理图或添加丝印，再回读结果并运行原生检查。

## UI 03 工作台

打开顶栏的 **AI 助手**，或按 `Ctrl + I`。宽屏上，板图、仪表和对话各占一栏，拖动分隔线可调宽度。小屏可以在板图和仪表之间切换，也可以把助手移到第二块屏幕。

### 在对话里读表、抓波

以无 MCU 的 LDO Rev C 电源板为例，沿着 3.3 V 输出测点走一遍。以下截图使用 v0.4.3 和测试仪表数据。

| 第一步 · 读万用表 | 第二步 · 看示波器 |
| --- | --- |
| ![助手读取 UT61E+ 并显示测量快照](assets/ui03-meter.png) | ![助手抓取 TBS2104B 的 CH1 波形并显示测量快照](assets/ui03-scope.png) |
| 选「输出电压」，对照板图找到 TP1 和 TP2。点击「读万用表」，核对 UT61E+ 的模式、单位和读数。 | 选「3V3 纹波检测」，从 TBS2104B 的 CH1 到 CH4 中任选一路连续查看。点「抓取波形」可取得新帧。 |

**要分析眼前这一帧？** 点「AI 诊断」，预览选定帧的统计摘要，确认后再发送。分析期间不会重新抓波。测量条件与当前步骤不符时，先按提示核对耦合和带宽。

### 把测量依据带进报告

核对探头位置后，点「写入并预览报告」。导出时可附上万用表读数和波形快照。每个测点保留当前判定对应的快照，复测会替换旧记录，切换工程前请先导出。

<details>
<summary>查看带万用表和示波器快照的报告</summary>

![报告预览展示两个测点对应的仪表快照，支持 Markdown、HTML 与打印 PDF](assets/ui03-report.png)

</details>

## v0.4.3 使用指南

将 ZIP 完整解压到新目录，保留 `_internal`、`cases` 和 `hardware`。如使用 TBS2104B，请先安装可用的 64 位 VISA 驱动。

**两种工作方式，按 Alt + C 切换**

### 伴随模式 · 在嘉立创 EDA 里跟着测点走

已经在嘉立创 EDA 专业版打开了 PCB？直接启动 ProbePilot。检测到可用的 EDA 会话后，工作台会自动同步当前工程。点击「伴随模式」，把精简后的调试面板放在 EDA 旁边，原来的画布留给你看板。

保持「自动推镜定位」开启，点一下「输出电压」，EDA 就会定位到对应焊盘。切换测试步骤，定位也跟着变。Rev C 电源板的 3V3 输出测点为 TP1，参考地为 TP2。

### 画布模式 · 打开工程，自动生成 PCB 视图

只有工程文件也可以开始。点「打开工程」，选择带 PCB 布局的嘉立创 EDA 工程，ProbePilot 会根据板框、器件和焊盘坐标自动绘制对应的 PCB 视图，无需手动上传板图。切换测试步骤，红黑表笔会指向对应测点。还可以切换 2D 和 3D 视角，对照手里的板子找位置。

> 从伴随模式返回时，点击「展开画布」即可。若启动时没有自动同步，请确认 EDA 已打开目标工程并能通过 CLI 连接，再点「同步 EDA」。本地工程可直接生成矢量视图，1:1 渲染实图需要连接 EDA，单独打开 PDF 则显示原理图。

## 第一次用，先试试电源板

1. 下载并解压 [Windows 64 位绿色版](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.3)，保留同目录的 `_internal` 文件夹，双击 `ProbePilot.exe`。
2. 打开「演示案例」，选择 LDO 电源板。先看 3.3 V 输出测点，再比较正常和反接示例。离线体验无需连接硬件或配置模型密钥。
3. 切换到纹波检测，观察探头提示和目标范围。完成后导出首板报告，记录异常和待复测项。

## 从测点到故障排查

| 你想解决的问题 | 可以让 ProbePilot 做什么 |
| --- | --- |
| 表笔落在哪里？ | 从工程提取网表和坐标，在 2D、3D 视图与 EDA 画布上定位测点。 |
| 电压和纹波怎么看？ | 根据步骤切换万用表和示波器探头提示。支持 UT61E+ 读数与 TBS2104B 单通道连续采集。 |
| 能让 LED 闪烁吗？ | 在支持的 MCU 上用 SWD 控制 GPIO，编排输出时序，或生成可烧录的 HEX 固件。 |
| 指令发了，灯没亮？ | 对照预期动画反馈实物状态，按引脚、限流电阻和 LED 的连接关系逐点排查。 |
| 原器件缺货了？ | 查找库存、价格和候选料，打开数据手册，核对脚位、额定值与温区后再决定是否替换。 |
| 维修后要复测什么？ | 用 HTML 或 Markdown 保存调试报告，也可以从浏览器打印为 PDF。 |

## 接入你的工作台

| 目标 | 准备 |
| --- | --- |
| 打开本地工程 | 选择「打开工程」，载入嘉立创 EDA 工程或 PDF 原理图。PDF 可识别范围取决于图纸内容。 |
| 与 EDA 双向联动 | 打开嘉立创 EDA 专业版工程。如需扩展桥，在「高级 → 扩展管理器 → 导入扩展」选择 [probepilot-bridge.eext](releases/probepilot-bridge.eext)。 |
| 连接仪器 | 确认驱动、仪表模式和通道。未连接时可用演示案例，回放结果只用于演示。 |
| 使用 AI | 从「设置」进入模型管理，选择服务商并配置自己的密钥，或连接本地 Ollama。未配置时可以使用离线故障树。 |

<details>
<summary><b>模型接入预设与验证进度</b></summary>

| 接入方式 | 预设 |
| --- | --- |
| OpenAI 兼容接口 | DeepSeek、通义千问、智谱、Kimi、豆包、MiniMax、腾讯混元、OpenAI |
| 独立接口 | Google Gemini、Anthropic Claude |
| 本地推理 | Ollama |

以上为内置连接预设。模型可用性取决于账户和服务配置，同版本多厂商横评仍在准备中。

</details>

<details>
<summary><b>查看历史演示 · v0.4.2</b></summary>

[90 秒演示](releases/ProbePilot-90s.mp4) · [中文字幕](releases/ProbePilot-90s.srt)

![反接、纹波超限及调试报告的离线示例](assets/orange-replay.gif)

</details>

## 版本迭代记录

| 日期 | 版本 | 主要变化 |
| --- | --- | --- |
| 2026-12-23 | **[v0.4.3](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.3) · 当前公测版** | UI 03 三栏工作台、AI 操作仪器、TBS2104B 实时波形、报告快照和 LDO Rev C。 |
| 2026-12-21 | **[v0.4.2](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.2)** | 新启动页和工作台，顶部切换测试步骤，集中显示读数与趋势。更新画布、伴随模式和异常回放演示。 |
| 2026-12-18 | **[v0.4.1](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.1)** | 万用表与示波器探头随步骤切换，自动发现关键信号，支持首板报告导出，并限制 AI 重复调用工具。 |
| 2026-12-18 | **v0.4.0** | AI 可查询 EDA 接口文档、执行脚本、检查画布。新增双主题、字体缩放、图片转丝印与原理图美化。 |
| 2026-12-17 | **v0.3.0** | 增加 PCB 分级审查、DRC 重复失败保护、丝印绘制与设计规范查询。 |
| 2026-12-15 | **v0.2.0** | 加入伴随模式、EDA 扩展桥、免 Keil 固件生成与烧录、立创现货平替、流式 AI 对话。 |
| 2026-12-12 | **v0.1.0** | 首个桌面原型，支持工程解析、测试计划、UT61E+ 读数和 SWD 引脚控制。 |

[完整更新日志](CHANGELOG.md) · [历史发行包](https://github.com/X-NB-C/ProbePilot-/releases)

**后续计划**　继续验证不同测点下的波形采集与诊断，完善回放匹配和替代料参数校验，补齐三套实板记录与同版本模型横评。

提交 [Issue](https://github.com/X-NB-C/ProbePilot-/issues) 时，请附上版本、板卡型号、操作步骤和脱敏截图。请勿上传密钥或未授权公开的工程。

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
