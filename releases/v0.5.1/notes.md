# ProbePilot 智测领航 v0.5.1 · Tektronix TBS1000C 全系实机适配与 12 大模型配置升级

> **你负责拿稳表笔，剩下的交给 AI。**

## 安装与升级

下载 **ProbePilot-v0.5.1-win64.zip**，完整解压到新文件夹，双击 **ProbePilot.exe**。请保留同目录的 `_internal`、`cases`、`hardware` 和 `extension`。无需手动下载仓库中的分卷。

## v0.5.1 核心更新

- **Tektronix TBS1000C 全系示波器原生适配（双通道实机验收）**：
  - 全面兼容 **Tektronix TBS1000C 系列**（`TBS1052C / TBS1072C / TBS1102C / TBS1202C` 双通道）与 **TBS2000B 系列**（2/4 通道），前端设备下拉框与 AI 助手自动识别真实型号，并在接入双通道机型时自动将通道选择器收缩为 `CH1 / CH2`。
  - **VISA + WinUSB 双后端免重装驱动**：自动兼容系统 NI/IVI VISA 与 Zadig WinUSB（内置 `pyvisa-py` + `libusb-1.0.dll`），无需切换或重装 Windows 驱动即可直接识别连接。
  - **修复 TBS1000C 实机固件 16-bit 字节序缺陷**：经 `TBS1102C（FV:v1.29.30）` 真机逐字节比对，改用原生 8-bit `DATA:WIDTH 1` 传输，彻底消除负值翻转与伪峰峰值，与 `ASCII` 逐点一致且刷新速度翻倍。
  - **示波器真实 8 格同屏量程 + 一键放大**：波形屏与导出 PNG 快照默认按示波器真实垂直量程（`V/div` × 8 格）1:1 同屏渲染，避免空载平线被自动放大成锯齿；顶部新增 **`⊞ 同屏` / `🔍 放大`** 一键切换按钮，方便按需观察毫伏级纹波细节。
- **12 家大模型全协议加固 & 模型配置内置 AI 助手**：
  - 全量更新 12 家厂商至最新官方模型 ID（DeepSeek `deepseek-flash`、通义 `qwen3.7-plus`、智谱 `glm-5.4`、Kimi `k3.2-flash`、豆包 `doubao-seed-2-2-turbo-261215`、MiniMax `MiniMax-M4`、混元 `hy4-flash`、Gemini `gemini-4-hydrogen`、Claude `claude-sonnet-5-6`、OpenAI `gpt-6.2-sol`、本地 Ollama、自定义 OpenAI 兼容端点）。
  - 补齐 Gemini 与 Anthropic 真 SSE 流式输出、OpenAI 兼容接口 400/422 参数自动降级重试、MiniMax HTTP 200 业务错误透传、实时在线拉取 `/models` 模型列表与一键批量测通。
  - 将 **「⚙ 模型配置」** 整合进右侧 AI 助手面板第 3 标签页，并内置 11 家厂商官方正版 SVG Logo 图标。
- **精简打包体积**：排除无关全局桌面库，Windows 绿色免安装包体积从 `54.7 MB` 精简至 **`22.7 MB`**，解压与启动更快。

## 验证与限制

- 通过全仓 **89 项自动化测试**（含 `TBS1000C` 专项测试、`TBS2104B` 协议测试、多厂商协议测试与自主调试 9 大验收场景）及全部前端 JS 语法检查。
- 已在真实 **Tektronix TBS1102C（`FV:v1.29.30`，WinUSB 驱动）** 上完成单帧实采、连续实时波形流与 8 格同屏量程验收。
- 已对独立解压后的 `ProbePilot-v0.5.1-win64.zip` 完成 `ProbePilot.exe` 启动、版本号 `0.5.1`、12 厂商配置、SVG 图标响应与 `libusb-1.0.dll` 内置校验。

**Windows ZIP 校验** · SHA-256

`2584bc41db471f78766ca844bb07365290951cb39f4fe8bd7b281912967fa181`

该校验值对应重新打包后的 `ProbePilot-v0.5.1-win64.zip`（23,849,258 字节），与仓库 12 个分片拼接结果一致。
