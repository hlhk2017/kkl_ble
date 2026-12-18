# KKL BLE - Home Assistant 蓝牙计量插座集成

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/integration)
[![HA Version](https://img.shields.io/badge/Home%20Assistant-2024.4%2B-blue.svg)](https://www.home-assistant.io/)
[![IoT Class](https://img.shields.io/badge/IoT%20Class-Local%20Polling-brightgreen.svg)](https://www.home-assistant.io/blog/2016/02/12/classifying-the-internet-of-things/#classifiers)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[简体中文](README_zh-Hans.md) | [繁體中文](README_zh.md) | [English](README.md)

专为 **控控乐 (KKL / Yunmu)** 蓝牙智能计量插座（**YM-S1-BE**、**YM-S1-BES** 系列）打造的 Home Assistant 自定义集成。

**100% 本地蓝牙离线通信**，完全不依赖任何外部云服务器和微信小程序 Token，支持秒级实时数据更新，并针对 ESPHome Bluetooth Proxy 做了抗干扰与断线自愈处理。

---

## 🌟 核心特性

* **100% 本地离线运行 (Zero-Cloud)**：
  * 直接通过本地蓝牙（BLE）与插座通信，开关控制和电量计量完全不经过云端。
  * 无需抓取微信小程序 Token、不依赖外网，即使家里断网也能稳定运行。
* **全自动自适应协议引擎 (Universal Adaptive Protocol Engine)**：
  * 自动探测、识别并锁定设备的原生通信协议，支持全系列控控乐插座：
    * **Mode 1 V5 掩码长帧**：帧头 `0xEC, 0xED`、由物理 MAC 导出的 XOR 掩码与 CRC16 校验种子（`YM-S1-BES V5`）。
    * **Mode 1 V4 掩码长帧**：`YM-S1-BES V4` 插座。
    * **Raw V5 明文短帧**：帧头 `0xCA, 0xC4`、18 字节明文格式（`YM-S1-BE V5`）。
  * **工作帧记忆持久化 (Working Frame Persistence)**：协商成功后自动把工作帧缓存到配置中，Home Assistant 重启或重新加载时**无需重新探测，约 100ms 即可连接**。
  * **每设备读载荷自动发现**：部分云牧/SRCN 设备的读载荷由云端按设备下发（形如 `[s, s^0x08, s]`），无法从 MAC 推导。在没有缓存且标准探测无响应时，集成会自动穷举 256 个可能值一次并持久化工作帧，之后直接复用。
* **高抗干扰与 Bluetooth Proxy 可靠性强化**：
  * **双层超时机制**：已锁定帧超时为 3.5 秒（容忍 Wi-Fi 网络抖动与 BLE ARQ 重传），探测帧提供 2 次重试、每次 1.5 秒超时（抵御单次射频丢包）。
  * **连接保持（Keep-Alive）架构**：轮询期间保持 BLE 连接，避免频繁断连重连导致 ESPHome Proxy 出现 GATT Error `-2`。
  * **瞬时丢包容错**：动态容错阈值，偶发 1~2 次蓝牙丢包不会闪烁为“不可用（Unavailable）”。
* **完整实时数据与 Home Assistant 能源仪表盘**：
  * 实时数值：电压 (V)、电流 (A)、实时功率 (W)、功率因数 (Power Factor)。
  * 累计统计：累计电量 (kWh)、累计费用、通电时长 (分钟)、碳排放量 (kg)、蓝牙信号强度 (RSSI)。
  * 累计电量使用 `total_increasing` 状态分类，可直接接入 Home Assistant 官方**能源仪表盘 (Energy Dashboard)**。
* **专属诊断传感器：解码模式 (`protocol_mode`)**：
  * 在 HA 设备页面的“诊断”区域实时显示当前锁定的通信协议（如 `Mode 1 V5 (掩码长帧)`、`Raw V5 (明文短帧)`），以及帧头、加密算法、数据包长度等详细属性。
* **安全保护与硬件控制**：
  * 继电器开关 (Switch)。
  * 上电默认状态 (Power-On Status)：可设置断电恢复供电后为“始终开启”、“始终关闭”或“恢复断电前状态”。
  * 告警与过载功率限制 (W) 及每度电费单价设置。
  * 实体按钮：同步数据、电量清零、时长清零、费用清零、全部清零。
* **极简现代化配置流程**：
  * 核心设置“数据轮询间隔”采用 HA 原生数字框选择器 (`NumberSelector`) 置顶。
  * 可选字段（序列号、Token、PIN 码）采用 HA 原生折叠分区（`Sections`）收纳，默认收起，界面清爽零负担。
  * 设备信息仅保留原生 `Bluetooth:` 连接标记，点击直接打开 HA 蓝牙广播监控。

---

## 🔌 支持的硬件规格

| 型号 | 固件版本 | 通信模式 | 数据包长度 | 加密校验方式 |
| :--- | :---: | :---: | :---: | :--- |
| **YM-S1-BES** | V5 | Mode 1 V5 | 38 Bytes | XOR 掩码 + CRC16 |
| **YM-S1-BES** | V4 | Mode 1 V4 | 38 Bytes | XOR 掩码 + CRC16 |
| **YM-S1-BE** | V5 | Raw V5 | 18 Bytes | 明文 |

> 插座通电后会持续发送蓝牙广播，广播名称通常带有 `YUNM` 前缀。

---

## 📦 安装指南

### 方法一：通过 HACS 安装（推荐）

1. 打开 Home Assistant 的 **HACS**。
2. 点击右上角的三个点，选择 **自定义存储库 (Custom repositories)**。
3. 输入本项目 GitHub 网址，类别选择 **集成 (Integration)**。
4. 在 HACS 搜索 **KKL BLE** 并点击下载。
5. 重新启动 Home Assistant。

### 方法二：手动安装

1. 下载本项目最新源代码 Release。
2. 将 `custom_components/kkl_ble` 文件夹复制到 Home Assistant 的 `config/custom_components/` 目录下。
3. 确认目录结构如下：
   ```text
   config/
   └── custom_components/
       └── kkl_ble/
           ├── __init__.py
           ├── manifest.json
           ├── config_flow.py
           ├── coordinator.py
           ├── sensor.py
           ├── switch.py
           ├── button.py
           ├── number.py
           ├── select.py
           ├── const.py
           ├── protocol/
           └── translations/
   ```
4. 重新启动 Home Assistant。

---

## ⚙️ 配置流程

### 1. 蓝牙自动发现 (Auto Discovery)

当插座插上电源，且位于 Home Assistant 本机蓝牙或 ESPHome Bluetooth Proxy 信号范围内：
1. 前往 **设置** > **设备与服务**。
2. 系统会自动弹出发现新设备 **KKL Socket XXXX**。
3. 点击 **配置 (Configure)**。
4. 确认设置表单：
   * **数据轮询间隔（秒）**：默认为 `30` 秒（蓝牙环境建议设置为 `10`~`60` 秒）。
   * **可选字段（默认折叠收起）**：
     * **设备序列号 (SN)**：可选（例如 `KK00264IEXXX`）。仅用于在 HA 设备信息卡片显示官方序列号；留空则自动使用 MAC 地址识别，**不影响本地计量**。
     * **微信小程序 Token**：可选。纯本地蓝牙控制**请留空**。
     * **PIN 码**：计量插座无需填写，**请留空**。
5. 点击 **提交** 即完成安装！

### 2. 手动添加设备

若没有自动弹出发现通知：
1. 前往 **设置** > **设备与服务** > **添加集成**。
2. 搜索 **KKL BLE**。
3. 从扫描到的蓝牙设备列表中选择你的设备，或选择 **手动输入 MAC 地址**。
4. 输入 12 位蓝牙 MAC 地址（例如 `26:04:18:00:XX:XX`），确认提交即可。

### 3. 修改选项

随时可以在 KKL BLE 集成卡片上点击 **配置**，快速调整轮询间隔或修改可选信息。

---

## 📊 实体与传感器列表

### 数值测量与状态实体

| 实体名称 | 域 (Domain) | 分类 | 说明 |
| :--- | :--- | :---: | :--- |
| **插座开关** | `switch` | - | 控制继电器开关 (On / Off) |
| **电压** | `sensor` | - | 实时交流电压 (V) |
| **电流** | `sensor` | - | 实时交流电流 (A) |
| **功率** | `sensor` | - | 实时有功功率 (W) |
| **功率因数** | `sensor` | - | 功率因数 (0.00 ~ 1.00) |
| **累计电量** | `sensor` | - | 累计消耗电量 (kWh) *(支持官方能源仪表盘)* |
| **累计费用** | `sensor` | - | 按设置电价计算的累计电费 |
| **累计通电时长** | `sensor` | 诊断 | 累计通电运行时间（分钟） |
| **碳排放量** | `sensor` | - | 预估碳排放总量 (kg) |
| **信号强度 (RSSI)** | `sensor` | 诊断 | 蓝牙接收信号强度 (dBm) |
| **解码模式** | `sensor` | 诊断 | 当前锁定的通信协议、帧头与加密详细属性 |

### 设置与控制实体

| 实体名称 | 域 (Domain) | 分类 | 说明 |
| :--- | :--- | :---: | :--- |
| **上电默认状态** | `select` | 配置 | 断电恢复供电后的继电器动作（`始终关闭`、`始终开启`、`恢复断电前状态`） |
| **电价** | `number` | 配置 | 每度电费单价（用于计算累计费用） |
| **功率限制** | `number` | 配置 | 过载功率限制阈值 (W) |
| **点动时长** | `number` | 配置 | 打开后的自动关闭倒计时秒数 |
| **同步数据** | `button` | 诊断（默认禁用） | 立即向插座发送查询请求进行手动更新（默认隐藏禁用） |
| **电量清零** | `button` | 配置 | 将累计电量归零重计 |
| **时长清零** | `button` | 配置 | 将累计计时归零重计 |
| **费用清零** | `button` | 配置 | 将累计费用归零重计 |
| **全部清零** | `button` | 配置 | 将所有统计数据一次全部归零 |

---

## ❓ 常见问题 (FAQ)

### Q: 参数中的“微信 Token”、“设备序列号”、“PIN 码”需要填写吗？
**完全不需要！全部留空才是最推荐的 100% 本地离线模式。**
* **微信 Token**：仅用于向云端 API 查询设备信息。留空会直接关闭云端客户端，响应更快且不依赖外网。
* **设备序列号 (SN)**：仅用于在 HA 设备信息卡片上显示官方序列号。本地蓝牙数据包加解密与校验码完全由硬件 MAC 计算，不依赖序列号。
* **PIN 码**：这是智能门锁等特殊设备的字段，计量插座完全不支持且不需要。

### Q: 如何搭配 ESPHome Bluetooth Proxy 使用？
完全不需要任何特殊设置！只要你的局域网内有运行 ESPHome Bluetooth Proxy（设置包含 `bluetooth_proxy: active: true`），Home Assistant 的蓝牙核心会自动选择信号最好的代理节点建立连接。集成内置的 Keep-Alive 连接保持机制能确保 Bluetooth Proxy 长时间稳定通信。

### Q: 如何将累计电量加入 Home Assistant 能源仪表盘 (Energy Dashboard)？
1. 打开 Home Assistant，前往 **设置** > **仪表盘** > **能源**。
2. 在 **单独的设备 (Individual devices)** 区域点击 **添加设备**。
3. 选择 `sensor.kkl_socket_xxxx_energy`（累计电量）。
4. 保存设置，等待约 1~2 小时让系统生成第一批统计柱状图。

---

## 📄 许可证 (License)

本项目采用 [MIT License](LICENSE) 开源许可。
