# ProbePilot（智测领航）— 绿色免安装发行版

> **让不会玩电子的人，拿到硬件，就能实现自己的想法！**  
> **面向嘉立创EDA 的独立桌面自主 AI 硬件 Agent 与实物联调工作台（AI Agent 赛道）**  
> 打通 **「嘉立创EDA 自主文档自查与任意脚本操控 — 多模态画布视觉自检 — 2D 1:1 实图/3D 表笔引导 — 万用表/示波器/SWD MCU IO 闭环 — 免 Keil 裸机编烧 — 立创商城实时现货平替」** 端到端硬件开发与调试闭环。
>
> `#嘉立创EDA AI生态热身赛` `#嘉立创EDA CLI API` `#AI Agent` · 🎵 **抖音实机日更**：**X的AI硬件怪物房**（抖音号：**`75585365048`**）

> [!IMPORTANT]
> **持续迭代开发中（公测安装包发布仓 · 最新版 `v0.4.1` 已发布！）**  
> 本项目正处于大赛高频迭代与真机实测打磨阶段。为保持研发节奏并方便电子爱好者与工程师**零环境配置直接体验最新版本**，本公开仓库现阶段专注于**持续发布 Windows 绿色免安装版安装包（Releases）、官方宣传片、版本更新日志（[CHANGELOG.md](CHANGELOG.md)）与使用文档**。  
> **完整工程源码**将在赛事评审与最终开源节点统一公开，欢迎点击右上角 **Star ⭐** 持续追踪迭代进度，也欢迎在 Issues 反馈体验建议！

<p align="center">
  <a href="https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.1/ProbePilot_Douyin_Opener_20s_1080p.mp4" title="点击观看 / 下载 20 秒 1080P 全高清 3D 宣传片">
    <img src="assets/v04_promo_cover.jpg" alt="ProbePilot v0.4.1 20秒 1080P 3D 宣传片封面" width="92%" />
  </a>
  <br />
  <strong>🎬 <a href="https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.1/ProbePilot_Douyin_Opener_20s_1080p.mp4">点击观看 / 下载 20 秒 1080P 有声 3D 宣传片（MP4 · 19.6 MB）</a></strong>
</p>

<p align="center">
  <img src="assets/gif_01_dualscreen_eda_linkage.gif" alt="ProbePilot × 嘉立创EDA专业版 毫秒级双屏实时联动实机录制" width="98%" />
  <br />
  <sub>▲ <strong>实机零滤镜录制 · 双屏毫秒级实时联动</strong>：左侧 ProbePilot 依次点击电源冷测 → 上电供电 → 纹波 → 复位沿 → UART 串口帧 → USB CC 识别，右侧嘉立创EDA专业版实时同步推镜与红/白焊盘高亮！</sub>
</p>

<table>
  <tr>
    <th width="50%" align="center">⚡ 电源（万用表）⇄ 信号（10X 示波器 CH1）自动切探头</th>
    <th width="50%" align="center">🛡️ 防接反高危拦截 · B/C 双主题秒切 · 一键导出体检报告</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/gif_02_dmm_vs_scope_switch.gif" alt="万用表与10X示波器探头自动切换动图" width="100%" /></td>
    <td align="center"><img src="assets/gif_03_safety_themes_report.gif" alt="防接反拦截双主题切换与一键出报告动图" width="100%" /></td>
  </tr>
</table>

<p align="center">
  <img src="assets/demo_v04_promo.gif" alt="ProbePilot v0.4.0 3D 实景演示动图" width="76%" />
  <br />
  <sub>▲ 20 秒 3D 宣传片动态预览：Blender 精密板卡微距 → 红/黑双表笔精准落针与光学脉冲 → 双主题旗舰工作台</sub>
</p>

---

## 1. 一键下载与 30 秒上手（免装 Python · 免装 EDA 插件 · 无硬件可直接体验）

### 下载最新版本 `v0.4.1`
前往右侧 **[Releases 页面](https://github.com/X-NB-C/ProbePilot-/releases/tag/v0.4.1)** 直接下载：
* **[`ProbePilot-v0.4.1-win64.zip`](https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.1/ProbePilot-v0.4.1-win64.zip)**（53.1 MB）— **Windows 64 位绿色免安装完整版**（**无需安装 Python、无需安装任何 EDA 插件**，已内置 10X 示波器/万用表双模探头切换、真实信号序列、一键首板体检报告导出、全部 5 套 AI Skills 与图像矢量化引擎，解压双击 `ProbePilot.exe` 即可 100% 正常使用！）
  * `SHA256`: `C7601AEAF31DBBE47A197236B3E6B959B79FE77E950C42CFEDA23BF21D5B4BC9`
* **[`ProbePilot_Douyin_Opener_20s_1080p.mp4`](https://github.com/X-NB-C/ProbePilot-/releases/download/v0.4.1/ProbePilot_Douyin_Opener_20s_1080p.mp4)**（19.6 MB）— **20 秒 1080P 有声 3D 宣传片**

### 启动步骤
1. 将 **`ProbePilot-v0.4.1-win64.zip`** 解压到任意文件夹；
2. **直接双击 `ProbePilot.exe`**，程序会自动启动本地服务并打开独立桌面工作台（`http://127.0.0.1:8765`）；
   * 若本机已打开**嘉立创EDA专业版**工程，ProbePilot 会自动同步当前工程与 1:1 PCB 实图；
   * **无实体外设也能完整体验**：内置正常 / 反接 / 短路 / 纹波 4 套确定性 Replay 仿真夹具 + 虚拟 IO 脉冲演示，加载内置演示案例或你自己的 `.epro2`/`.eprj3`/`.pdf` 即可立刻体验；
   * 点击左上角 **📄 导出报告** 一键生成离线 HTML / 可打印 PDF / Markdown《首板硬件调试与体检报告》；点击右上角 **⚙ 设置** 可一键切换深/浅双主题并调节 **85%–145% 全局字体**。

> [!NOTE]
> **Windows SmartScreen 安全提示说明**：独立打包的开源测试版 `.exe` 尚未购买商业代码签名证书，首次双击时 Windows Defender 可能弹出“已保护你的电脑”提醒，点击 **「更多信息」→「仍要运行」** 即可正常启动（每次发版均附带官方 SHA256 校验值供核对）。

---

## 2. 全新 v0.4.0 旗舰界面与实机联调效果

<table>
  <tr>
    <th width="50%" align="center">① 方案 B · 德系钛灰暗夜仪器风（毫米标尺 + 实时波形 + 停靠 AI）</th>
    <th width="50%" align="center">② 方案 C · 极简陶瓷亮色工程室（一键秒切 + 高对比深色 PCB 视口）</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/v04_ui_dark_titanium.jpg"><img src="assets/v04_ui_dark_titanium.jpg" alt="德系钛灰暗夜工业工作台" width="100%" /></a></td>
    <td align="center"><a href="assets/v04_ui_light_ceramic.jpg"><img src="assets/v04_ui_light_ceramic.jpg" alt="极简陶瓷亮色工程室" width="100%" /></a></td>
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
    <th width="50%" align="center">⑤ 3D 精密表笔落针与光学锁点示意</th>
    <th width="50%" align="center">⑥ 开源验证板 <code>ProbePilot_Case02_ESP32</code> 3D 实图</th>
  </tr>
  <tr>
    <td align="center"><a href="assets/v04_3d_probe_touchdown.jpg"><img src="assets/v04_3d_probe_touchdown.jpg" alt="3D精密表笔落针实景" width="100%" /></a></td>
    <td align="center"><a href="assets/06_esp32_3d_render.jpg"><img src="assets/06_esp32_3d_render.jpg" alt="ESP32验证板3D渲染" width="100%" /></a></td>
  </tr>
</table>

> 💡 点击任意图片可查看大图；所有展示均为本地实机运行真实截屏、嘉立创 EDA Pro V4 实时渲染画面与 Blender 3D 实景合成。

---

## 3. 为什么做 ProbePilot？

硬件工程师和电子爱好者打样回板、或复刻开源工程时，最耗时间且最容易烧板的环节往往不是画图，而是**“上电调试与排障无从下手”**：
* 不知道先测哪些测试点、冷测阻值/上电电压/纹波基准是多少；
* 表笔接反、电源对地短路难以第一时间拦截；
* MCU 引脚与外设 IO 联调反复折腾 Keil/CubeMX 环境，外设无响应时分不清是硬件焊接、驱动链路还是固件配置问题；
* BOM 缺货或遇到扩展库换料费时，难找满足封装/耐压/电流硬约束的现货平替。

**ProbePilot（智测领航）** 把纸面原理图/PCB 直接连到你的**实验台万用表、示波器、SWD 烧录口（MCU GPIO / 外设寄存器直控）与立创商城**，并赋予内置 AI 像资深硬件工程师一样**自主查官方文档、写脚本操控嘉立创EDA并亲眼看图验收**的能力。

---

## 4. 核心功能一览

### ① 自主全栈 AI 硬件与嘉立创EDA Agent（告别死工具打补丁）
* **官方 API 文档实时自查 + 万能脚本执行**：内置 **`eda_doc_query`**（直连 `lceda-pro doc api`）与 **`eda_eval_js`**（安全 `--code-file` 执行引擎，内置防删白底 A4 图框与禁用自带自动布线护栏），无论是更新/重建铺铜、加泪滴、改参数/丝印、查 DRC 还是导出，AI 都能自主查文档并遇错自修。
* **多模态画布视觉自检闭环**：内置 **`eda_capture_canvas`**，改完图静默截取原理图/PCB 实图直接回传给大模型（DeepSeek/Gemini/Claude/GPT-4o 均原生支持多模态识图）**亲眼验收并自修**，同时在聊天气泡内展示可放大缩略图。
* **安全工程计算沙箱 + 模块化按需 Skills**：内置 **`engineering_calc`**（IPC-2221 载流线宽、分压电阻、RC 滤波与精确坐标计算）及 5 套按需加载 `skills/*/SKILL.md`（通用 CLI Agent、只读 12 项 PCB 工艺体检、原理图规范与一键美化、照图矢量化绘丝印、Gerber 交付一致性闸门）。
* **10+ 全球主流模型一键切换**：内置 DeepSeek、通义千问 Qwen、智谱 GLM、Kimi、豆包 Doubao、MiniMax、腾讯混元、Google Gemini、Anthropic Claude、OpenAI 及本地 Ollama（静态网表前缀实现 **90%~97% KV 缓存命中**，API Key 仅存本机永不上传）。

### ② 一句话让 AI 操控真实电路板（3 根线 · 免 Keil · 零固件直控 IO）

只需用常见的 **CMSIS-DAP / DAPLink / WCH-Link / ST-Link** 把 **`SWDIO` / `SWCLK` / `GND`** 3 根线接到板子烧录口（已适配 **STM32F1 / F4 / F7 / G4 / L4 / H7**、**LKS32** 与 **ESP32 USB-串口**），**不用装 Keil / STM32CubeIDE / GCC、不用写一行 C 代码**——因为内置 AI 已经读懂了你整块板的原理图网表，直接用自然语言跟 AI 对话即可操控物理硬件：

| 你只需对 AI 说一句话 | ProbePilot 底层真实执行动作 |
| :--- | :--- |
| *“帮我读下这颗芯片，看看型号和里面有没有程序。”* | **`probe_swd_chip`**：SWD 握手读取 ARM `CPUID`、`DBGMCU_IDCODE` 与 Flash 向量表，秒报真实型号、内核架构与片内程序运行态。 |
| *“把 PA4 拉高使能外设 / 让 PE9 输出 2Hz 脉冲，测完恢复。”* | **`control_gpio`**：**零固件、不擦 Flash**，自动开启端口 RCC 时钟、配好 GPIO 并向 32 位 **`BSRR` 原子寄存器**写电平或脉冲；说“停止”即释放并恢复原程序。 |
| *“让 PE9 和 PE10 按 300ms 交替翻转 / 跑二进制计数激励。”* | **`run_gpio_sequence`**：自然语言直译多路毫秒时序帧，同端口单次 32 位 BSRR 原子写入，零错频、界面与实物板 **`<5ms` 锁步同步**。 |
| *“把这套 IO 时序编译成固件烧进 Flash，拔掉下载器自己跑。”* | **`build_and_flash_gpio_firmware`**：内置纯 Python **ARM Cortex-M Thumb-1 + SysTick 裸机机器码编译器**，1 秒生成约 **230 字节 `.hex`** 经 SWD 烧入 Flash 并复位脱机运行（也支持 `flash_firmware` 直接烧已有 `.hex`/`.bin`）。 |
| *“别停板子原程序，测一下 PE9 实际频率 / 读下寄存器。”* | **`monitor_gpio_pin` + `read/write_swd_memory`**：无侵入高速采样 `IDR` 实测频率与占空比；安全读写 32 位外设寄存器并回读校验。 |

* **防炸板硬安全护栏**：纯电源/模拟板自动拦截一切 SWD 操作（`NO_MCU_DETECTED`）；底层硬拦截 Flash 控制/选项字节危险地址写入，绝不让 AI 把芯片写锁变砖；未接实物烧录器时自动优雅降级为同频虚拟仿真模式。

### ③ 电源（万用表）⇄ 信号（示波器）双模探头 + 一键首板体检报告
* **电源与信号严格分治**：冷测与直流供电自动展示 **红/黑万用表双表笔 + UT61E+ USB-HID 实时读数（防接反/防短路高危拦截）**；切到电源纹波、复位沿（`ESP_EN`/`NRST`）、启动电平（`ESP_BOOT`/`BOOT0`）、串口帧（`UART_TX`）、`USB_CC1` 或 MCU IO 时，自动切换 **10X 黄环示波器 CH1 探头 + 鳄鱼地夹 + 深色示波器波形屏**，并按人体工学避开密脚 Type-C 自动落针 0603 电阻/按键/排针大焊盘。
* **一键导出《首板硬件调试与体检报告》**：自动汇总测试台账、防反接/短路拦截记录、BOM 工程余量体检、SWD 激励、EDA 审板与 AI 排障结论及内嵌 1:1 PCB 实图，一键导出离线 **HTML（支持直接打印 PDF）** 与 **Markdown** 交付文档。
* **B/C 双主题旗舰工作台 + 全格式兼容**：德系钛灰暗夜仪器 ⇄ 极简陶瓷亮色工程室一键切换，支持 **85%–145% 全局字体缩放**、伴随驾驶舱（`Alt+C`）及 `.epro2` / `.epru` / `.epro` / `.eprj3` / 通用 PDF / 在线 EDA 会话实时同步。

### ④ BOM 方案余量体检 + 立创商城实时现货平替
* 自动体检电容耐压降额、限流电流、LDO 压差裕量与扩展库换料费提醒；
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

完整版本迭代记录见 **[CHANGELOG.md](CHANGELOG.md)**：
* ✅ `v0.1.0` — 工程解析、安全测试规划、UT61E+ 直连、SWD MCU GPIO 直控与桌面工作台
* ✅ `v0.2.0` — 伴随驾驶舱模式、免 Keil ARM 裸机编烧、立创实时现货平替闭环、`.eext` 毫秒级直连、97% KV 缓存流式 AI 副驾
* ✅ `v0.3.0` — 严格只读在线 PCB 工程审板体检（P0/P1/P2）、DRC 拥堵 2 次熔断、无网络丝印自由绘图与按需领域规范库
* ✅ `v0.4.0` — 自主全栈嘉立创 EDA Agent 内核（文档自查 + 万能脚本 + 视觉自检 + 计算沙箱）、全新 B/C 双主题旗舰 UI、全局字体缩放与设置中心、原生多模态照图绘丝印、原理图一键规范美化与 20 秒 1080P 3D 宣传片
* ✅ **`v0.4.1`（当前最新）** — **电源（万用表）⇄ 信号（10X 示波器 CH1）探头与仪表屏双模自动切换、真实关键信号序列自动发现、一键导出《首板硬件调试与体检报告》（HTML/PDF/MD）、AI Agent 规范工具层收敛与防循环熔断**
* 🔄 `v0.5.0`（开发中）— 泰克实时示波器大窗镜像与按测点自动配表、10+ 全球模型最新型号与流式协议补齐、3 套开源验证板卡全闭环与终评完整开源发布

---

## 6. 关注抖音实机日更与体验交流

项目每天持续更新真机实测与开发进度，欢迎抖音搜索 **`75585365048`** 或扫码关注 **「X的AI硬件怪物房」**，也欢迎在 GitHub [Issues](https://github.com/X-NB-C/ProbePilot-/issues) 提需求与反馈建议：

<p align="center">
  <img src="assets/douyin_qr.jpg" alt="抖音扫码关注 X的AI硬件怪物房（抖音号：75585365048）" width="240" />
  <br />
  <strong>🎵 抖音号：<code>75585365048</code>（X的AI硬件怪物房）</strong>
</p>

---

## 7. 致谢与参考（Acknowledgments）

* **嘉立创EDA专业版官方 CLI API 与文档**：感谢嘉立创EDA团队开放 `lceda-pro` CLI 与 `cli-for-ai` 自动化体系，使桌面自主硬件 Agent 得以与原生工程深度联动。
* **PCB 工程审板与画图规范思路参考**：ProbePilot 辅助扩展中的只读工程体检分级（P0/P1/P2）、盘中孔/悬空死端等工艺核查维度、DRC 拥堵 2 次熔断及按需领域规范查询等工程思路，参考并受益于社区作者 `staystrongluo-eng` 的开源项目 [`staystrongluo-eng/lceda-layout-skill`](https://github.com/staystrongluo-eng/lceda-layout-skill)。该部分为 ProbePilot 整体功能中的轻量辅助模块，相关在线实时检测与 CLI 交互代码均由 ProbePilot 独立重新设计实现。

---

## License

MIT License
