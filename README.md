# ProbePilot（智测领航）— 绿色免安装发行版

> **面向嘉立创EDA 的独立桌面 AI 硬件调试与实物联调 Agent（AI Agent 赛道）**  
> 打通 **「嘉立创EDA 全格式工程解析 — 2D 1:1 实图/3D 表笔引导 — 万用表/示波器/SWD 真机闭环 — 免 Keil 裸机编译烧录 — AI 硬件副驾（97% 缓存命中）— 立创商城实时现货平替与 EDA 一键放置」** 的端到端硬件调试闭环。
>
> `#嘉立创EDA AI生态热身赛` `#嘉立创EDA CLI API` `#AI Agent`

> [!IMPORTANT]
> **持续迭代开发中（公测安装包发布仓）**  
> 本项目正处于大赛高频迭代与真机实测打磨阶段。为保持研发节奏并方便电子爱好者与工程师**零环境配置直接体验最新版本**，本公开仓库现阶段专注于**持续发布 Windows 绿色免安装版安装包（Releases）、版本更新日志（[CHANGELOG.md](CHANGELOG.md)）与使用文档**。  
> **完整工程源码**将在赛事评审与最终开源节点统一公开，欢迎点击右上角 **Star ⭐** 持续追踪每日迭代进度，也欢迎在 Issues 反馈体验建议！

<p align="center">
  <img src="assets/demo_overview.gif" alt="ProbePilot 实机联调与功能演示动图" width="92%" />
  <br />
  <sub>▲ 实机演示动图：1:1 嘉立创 PCB 实图导览 → 伴随驾驶舱 2D/3D 实时分屏联动 → UT61E+ 异常拦截与 AI 红框溯源 → 立创商城实时现货平替</sub>
</p>

---

## 1. 实机界面与联调效果一览

<table>
  <tr>
    <th width="50%" align="center">① 1:1 嘉立创 PCB 实图 + 红/黑表笔防错导览</th>
    <th width="50%" align="center">② 伴随驾驶舱 ↔ 原版嘉立创 EDA 实时分屏联动</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/01_workbench_1to1_pcb.jpg"><img src="assets/01_workbench_1to1_pcb.jpg" alt="1:1 PCB 实图与表笔导览" width="100%" /></a></td>
    <td align="center"><a href="assets/02_companion_eda_linkage.jpg"><img src="assets/02_companion_eda_linkage.jpg" alt="伴随模式与嘉立创EDA实时联动" width="100%" /></a></td>
  </tr>
  <tr>
    <th width="50%" align="center">③ UT61E+ 短路/反接拦截 + AI 沿网表红框溯源</th>
    <th width="50%" align="center">④ BOM 余量体检 + 立创商城实时库存/价格平替</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/03_ut61e_ai_diagnosis.jpg"><img src="assets/03_ut61e_ai_diagnosis.jpg" alt="UT61E+实测报警与AI红框溯源" width="100%" /></a></td>
    <td align="center"><a href="assets/04_lcsc_bom_substitute.jpg"><img src="assets/04_lcsc_bom_substitute.jpg" alt="立创商城实时现货平替" width="100%" /></a></td>
  </tr>
  <tr>
    <th width="50%" align="center">⑤ 内置 AI 顶层丝印自由绘图 + 只读审板实测（0 DRC）</th>
    <th width="50%" align="center">⑥ 开源验证板 <code>ProbePilot_Case02_ESP32</code> 3D 实图</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/05_ai_silkscreen_heart.jpg"><img src="assets/05_ai_silkscreen_heart.jpg" alt="AI丝印自由绘图实测" width="100%" /></a></td>
    <td align="center"><a href="assets/06_esp32_3d_render.jpg"><img src="assets/06_esp32_3d_render.jpg" alt="ESP32验证板3D渲染" width="100%" /></a></td>
  </tr>
</table>

> 💡 点击任意图片可查看大图；所有展示均为本地实机运行真实截屏与嘉立创 EDA Pro V4.1.128 实时渲染画面。

---

## 2. 一键下载与 30 秒上手（无需安装 Python）

### 下载最新版本
前往右侧 **[Releases 页面](https://github.com/X-NB-C/ProbePilot-/releases)**（或直接点击本仓 [`releases/`](releases/) 目录）下载：
* **[`ProbePilot-v0.3.0-win64.zip`](releases/ProbePilot-v0.3.0-win64.zip)**（41.5 MB）— **Windows 64 位绿色免安装完整版**（**无需安装 Python、无需安装任何 EDA 插件**，解压双击 `ProbePilot.exe` 即可 100% 正常使用全部功能！）
  * `SHA256`: `C396BD868AA33A296D7E8B518782D155459227DD2112D9A9BDFFF7871A3ADB04`

### 启动步骤
1. 将 **`ProbePilot-v0.3.0-win64.zip`** 解压到任意文件夹；
2. **直接双击 `ProbePilot.exe`**，程序会自动启动本地服务并打开独立桌面工作台（`http://127.0.0.1:8765`）；
   * 若本机已打开**嘉立创EDA专业版**工程，ProbePilot 会自动同步当前工程与 1:1 PCB 实图；
   * 也可点击顶部 **「打开工程」** 加载本地 `.epro2` / `.epro` / `.eprj3` / `.pdf` 原理图；
   * 手头暂无实物板卡与万用表？点击右上角 **「演示案例」** 即可体验完整离线 Replay 排障流程。

> [!NOTE]
> **Windows SmartScreen 安全提示说明**：独立打包的开源测试版 `.exe` 尚未购买商业代码签名证书，首次双击时 Windows Defender 可能弹出“已保护你的电脑”提醒，点击 **「更多信息」→「仍要运行」** 即可正常启动（每次发版均附带官方 SHA256 校验值供核对）。

---

## 3. 为什么做 ProbePilot？

硬件工程师和电子爱好者打样回板、或复刻开源工程时，最耗时间且最容易烧板的环节往往不是画图，而是**“上电调试与排障无从下手”**：
* 不知道先测哪些测试点、冷测阻值/上电电压/纹波基准是多少；
* 表笔接反、电源对地短路难以第一时间拦截；
* MCU 引脚与外设 IO 联调反复折腾 Keil/CubeMX 环境，外设无响应时分不清是硬件焊接、驱动链路还是固件配置问题；
* BOM 缺货或遇到扩展库换料费时，难找满足封装/耐压/电流硬约束的现货平替。

**ProbePilot（智测领航）** 把纸面原理图/PCB 直接连到你的**实验台万用表、示波器、SWD 烧录口（MCU GPIO / 外设寄存器直控）与立创商城**。

---

## 4. 核心功能一览

### ① 嘉立创EDA 全格式解析 + 2D 1:1 实图 / 3D 伴随驾驶舱
* **全格式兼容**：支持嘉立创EDA V4 **`.epro2` / `.epru`**、V3 **`.epro` / `.eprj3`**、第三方开发板 **通用 PDF 原理图**，以及**实时同步正在运行的嘉立创EDA专业版会话**。
* **无型号硬编码的电路拓扑识别**：基于 SWD/JTAG、晶振邻接与 I/O 网络自动识别 MCU（已实测 STM32 / ESP32 / 凌鸥 LKS32 等），支持自动追踪**经排针飞线引出的板外 IO 驱动链路**。
* **双模式工作台**：标准三栏调试台 + **伴随驾驶舱模式**（与嘉立创EDA 左右分屏零遮挡），支持 2D 焊盘红青双圈精准高亮与 3D 立体联动。

### ② 真机仪器与 MCU IO 直控闭环（真机 + 离线 Replay 双模式）
* **优利德 UT61E+ 万用表免驱直连**：纯 USB-HID 实时读取 DCV / OHM / CONT，自动判定**表笔接反高危拦截、对地短路、过压/欠压**；同时支持标准 SCPI 示波器纹波采集。
* **MCU SWD 烧录口直控 IO & 免 Keil 裸机固件编烧**：
  * **无固件接管任意 MCU GPIO & 原子级多路 IO 同步时序引擎**：通过 SWD 直接读写外设寄存器，单时钟源同端口一次 BSRR 原子写入，实现零错频多路电平翻转、脉冲激励、二进制编码与任意自定义 IO 帧序列（用于外设驱动、片选/使能信号、硬件激励与状态指示验证，界面与实物板 `<5ms` 锁步同步）；
  * **免 Keil / 免 GCC 裸机固件编译烧录**：直接根据网表引脚与有效电平生成 ARM Cortex-M Thumb-1 + SysTick 机器码 `.hex` 并经 SWD（J-Link / CMSIS-DAP）一键烧进 Flash 脱机运行。
* **无硬件离线 Replay 模式**：内置正常/表笔反接/对地短路/纹波超标/IO 驱动故障等多种仿真夹具，无万用表与开发板也可完整体验。

### ③ 自主全栈 AI 硬件与 EDA Agent（多模型兼容 + 90%~97% KV 缓存命中）
* **10+ 全球主流模型一键切换**：内置 DeepSeek、通义千问 Qwen、智谱 GLM、Kimi、豆包 Doubao、MiniMax、腾讯混元、Google Gemini、Anthropic Claude、OpenAI 及本地 Ollama 适配（API Key 仅保存在本机，永不上传，全厂商支持原生多模态识图）。
* **真机工具闭环**：AI 可直接自主调用 SWD 探测芯片/程序状态、直控单路/多路 MCU GPIO 同步时序激励、免 Keil 编译烧录固件、无侵入 IO 测频、读写 32 位外设寄存器、读万用表实时数值、查立创现货平替与定位器件。
* **自主嘉立创EDA Agent 扩展闭环**：依托官方 `lceda-pro` CLI 的 **实时 API 文档自查（`doc api`）+ 通用安全脚本执行（`--code-file`）+ 多模态画布视觉自检闭环 + 安全工程计算沙箱 + 模块化按需 Skills**，AI 可自主完成修原理图、更新/重建铺铜、照图画丝印、只读 12 项 PCB 工艺体检（P0/P1/P2）与 Gerber 交付一致性校验，并在改动后截实图自检修正。

### ④ BOM 方案余量体检 + 立创商城实时现货平替
* 自动体检电容耐压降额、LED 限流电流、LDO 压差裕量与扩展库换料费提醒；
* **立创实时现货检索**：免开 EDA 也能秒查实时库存、参考单价、基础库/扩展库标识与原厂 PDF 数据手册；自动拦截封装/耐压/电流不兼容器件，支持 **一键跳转立创商城查价下单** 与 **一键挂载到嘉立创EDA鼠标直接放置**。

---

<details>
<summary><strong>⚡ 进阶可选：导入 <code>.eext</code> 极速联动扩展（不装亦可 100% 正常使用，点此展开）</strong></summary>

<br />

ProbePilot 默认直接通过嘉立创官方 `lceda-pro` CLI 联动，**完全不需要安装任何扩展即可使用全部功能**。  
如果你希望将点击步骤同步 EDA 高亮的响应进一步压缩至 **`<50ms`**，并开启“在嘉立创 EDA 中点选器件反向同步回工作台”的双向联动，可按需导入随包附带的 [`probepilot-bridge.eext`](releases/probepilot-bridge.eext)（`SHA256`: `B1406B9A120F2D0712E1D973F11DF2B38697AB1FAF7EE0FCD7CDFD0C69F187D3`）：

1. 打开嘉立创EDA专业版 → 顶部菜单 **「高级」→「扩展管理器」** → **「导入扩展」** → 选择安装包 `extension/` 目录里的 `probepilot-bridge.eext`；
2. 启用 **「ProbePilot 智测领航」** 并勾选 **「外部交互权限」**（仅连接本机 `127.0.0.1:8765`）；
3. 开启后工作台右上角显示 **`🧩 插件直连`**，点击调试步骤瞬间同步 EDA 画布。

</details>

---

## 5. 更新日志与迭代计划

完整版本迭代记录见 **[CHANGELOG.md](CHANGELOG.md)**。当前重点迭代方向：
* ✅ `v0.1.0` — 工程解析、安全测试规划、UT61E+ 直连、SWD MCU GPIO 直控与桌面工作台
* ✅ `v0.2.0` — 伴随驾驶舱模式、免 Keil ARM 裸机编译烧录、立创实时现货平替闭环、`.eext` 毫秒级直连、97% KV 缓存流式 AI 副驾
* ✅ `v0.3.0` — 新增嘉立创 EDA 辅助画图/修图与无网络丝印自由绘图、严格只读在线 PCB 工程审板体检（P0/P1/P2）、DRC 拥堵 2 次熔断与按需领域设计规范库
* 🔄 `v0.4.0`（开发中）— 3 套开源验证板卡实测闭环、10+ 全球模型统一基准实测报告与正式开源源码准备

---

## 6. 致谢与参考（Acknowledgments）

* **嘉立创EDA专业版官方 CLI API 与文档**：感谢嘉立创EDA团队开放 `lceda-pro` CLI 与 `cli-for-ai` 自动化体系，使桌面调试副驾得以与原生工程深度联动。
* **PCB 工程审板与画图规范思路参考**：ProbePilot 辅助扩展中的只读工程体检分级（P0/P1/P2）、盘中孔/悬空死端等工艺核查维度、DRC 拥堵 2 次熔断及按需领域规范查询等工程思路，参考并受益于社区作者 `staystrongluo-eng` 的开源项目 [`staystrongluo-eng/lceda-layout-skill`](https://github.com/staystrongluo-eng/lceda-layout-skill)。该部分为 ProbePilot 整体功能中的轻量辅助模块，相关在线实时检测与 CLI 交互代码均由 ProbePilot 独立重新设计实现。

---

## License

MIT License
