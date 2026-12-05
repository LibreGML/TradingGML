<div align="center">

# TradingGML

**金融交易计算器 · 本地优先的 Android 工具箱**

[![Release](https://img.shields.io/github/v/release/LibreGML/TradingGML?style=for-the-badge&color=F59E0B&logo=android&logoColor=white)](https://github.com/LibreGML/TradingGML/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Material 3](https://img.shields.io/badge/Material-3-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io)

[![Offline](https://img.shields.io/badge/No%20Internet-Offline%20by%20Design-0EA5E9?style=for-the-badge&logo=wifi&logoColor=white)](#隐私与数据)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/LibreGML/TradingGML?style=for-the-badge&color=818CF8&logo=github&logoColor=white)](https://github.com/LibreGML/TradingGML/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/LibreGML/TradingGML?style=for-the-badge&color=64748B&logo=git&logoColor=white)](https://github.com/LibreGML/TradingGML/commits/master)

一套为合约、利率与资产配置而做的离线计算工具集：**只做计算，不做交易**。
账本、密码与笔记全部留在本机，应用甚至没有申请网络权限。

</div>

---

## 界面一览

<div align="center">

<table align="center" cellspacing="0">
  <tr>
    <td align="center" width="30%">
      <a href="docs/screenshots/home-trading.jpg"><img src="docs/screenshots/home-trading.jpg" width="240" alt="交易计算器 · 合约收益界面"></a>
      <br>
      <sub><b>01 · 交易计算器</b><br>保证金 · 盈亏 · 收益率</sub>
    </td>
    <td align="center" width="30%">
      <a href="docs/screenshots/finance-01.jpg"><img src="docs/screenshots/finance-01.jpg" width="240" alt="莹钞钱包 · 账本总览界面"></a>
      <br>
      <sub><b>02 · 莹钞钱包</b><br>余额 · 本地日历 · 记录</sub>
    </td>
    <td align="center" width="30%">
      <a href="docs/screenshots/finance-02.jpg"><img src="docs/screenshots/finance-02.jpg" width="240" alt="基本法 · 规则与奖励界面"></a>
      <br>
      <sub><b>03 · 基本法</b><br>行为规则 · 罚则 · 奖励申报</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="30%">
      <a href="docs/screenshots/password-vault.jpg"><img src="docs/screenshots/password-vault.jpg" width="240" alt="密码保险箱界面"></a>
      <br>
      <sub><b>04 · 密码保险箱</b><br>列表管理 · 指纹解锁 · 导出</sub>
    </td>
    <td align="center" width="30%">
      <a href="docs/screenshots/flappy-bird.jpg"><img src="docs/screenshots/flappy-bird.jpg" width="240" alt="飞行小鸟游戏界面"></a>
      <br>
      <sub><b>05 · 飞行小鸟</b><br>内置 Flappy Bird，纯本地玩法</sub>
    </td>
    <td align="center" width="30%">
      <a href="docs/screenshots/sms-simulator.jpg"><img src="docs/screenshots/sms-simulator.jpg" width="240" alt="短信模拟器界面"></a>
      <br>
      <sub><b>06 · 短信模拟</b><br>演示通话与短信记录</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="3">
      <a href="docs/screenshots/widget.jpg"><img src="docs/screenshots/widget.jpg" width="700" alt="桌面小部件 · 纪念日卡片"></a>
      <br>
      <sub><b>07 · 桌面小部件</b><br>AppWidget 纪念日卡片，点击直达应用，配合通知做提醒</sub>
    </td>
  </tr>
</table>

</div>

> 截图取自真机运行，卡片可点击查看原图。

<details>
<summary><b>目录</b></summary>

- [核心功能](#核心功能)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
- [权限说明](#权限说明)
- [项目结构](#项目结构)
- [隐私与数据](#隐私与数据)
- [已知限制](#已知限制)
- [使用须知](#使用须知)
- [许可证](#许可证)

</details>

## 核心功能

### 交易计算器

主页用 ViewPager2 横向切换 5 个标签，输入即算，全部本地完成：

| 计算器 | 说明 |
| :--- | :--- |
| **CFD 收益** | 输入合约规模、数量、杠杆与开/平仓价，输出占用保证金、盈亏与收益率 |
| **利率转换** | 在不同利率口径之间换算，并推演复利结果 |
| **财务波动率** | 由月度收支波动估算储蓄系数，衡量现金流的稳定性 |
| **ETF 补仓** | 多次买入后重算平均成本、持仓与浮动盈亏 |
| **永久投资组合** | 按目标比例给出资产配置与再平衡建议 |

### 效率工具

- **临时笔记**：基于 Markwon 的 Markdown 编辑与即时预览，支持表格、任务列表与 HTML。
- **密码保险箱**：RecyclerView 列表管理账户口令，支持指纹解锁，并可把全部条目导出为 JSON。
- **应用设置**：在主界面内直接打开设置面板，分别控制笔记、密码与自律模块的指纹保护。

### 个人向扩展（作者自用）

- **莹钞钱包**：本机记账与本机日历，余额、累计与记录一目了然。
- **基本法**：条文化的行为约束与罚则，配合"奖励申报"形成正向闭环。
- **飞行小鸟**：内置 Flappy Bird，纯本地玩法。
- **短信模拟**：在成为默认短信应用后，写入演示用的短信与通话记录。

## 技术栈

| 类别 | 选型 |
| :--- | :--- |
| 语言 / 工具链 | Kotlin 2.0.21 · AGP 8.11.1 · Gradle 8.13 |
| SDK | compileSdk 36 · targetSdk 36 · minSdk 29（Android 10） |
| 架构与 UI | 单 Activity 多 Fragment · ViewPager2 · TabLayout · Material Design 3 |
| 视图绑定 | ViewBinding（无 findViewById） |
| 存储 | SharedPreferences · 应用私有文件 · Downloads 目录导出 JSON |
| 安全 | AndroidX Biometric 1.1.0（指纹解锁） |
| Markdown | Markwon 4.6.2（core / html / ext-tables / ext-tasklist / recycler） |
| 序列化 | Gson 2.10.1 |
| 构建优化 | R8 代码压缩 + 资源裁剪（release 构建） |

## 快速开始

### 直接安装

前往 [Releases](https://github.com/LibreGML/TradingGML/releases/latest) 下载 `app-debug.apk`，在设备上允许"安装未知来源应用"后即可安装。

### 从源码构建

```bash
# 1. 克隆
git clone https://github.com/LibreGML/TradingGML.git
cd TradingGML

# 2. 构建 Debug 包
./gradlew assembleDebug
# 产物：app/build/outputs/apk/debug/app-debug.apk

# 3. 安装到已连接的设备
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

也可以直接用 Android Studio 打开项目，等待 Gradle Sync 完成后点击 Run。

| 环境 | 要求 |
| :--- | :--- |
| Android Studio | Narwhal 3 Feature Drop（2025.1.3）或更高 |
| JDK | 17 |
| Gradle | 8.13（随 wrapper 提供，无需手动安装） |
| 设备 | Android 10（API 29）及以上 |

## 权限说明

| 权限 | 用途 | 是否必需 |
| :--- | :--- | :--- |
| `POST_NOTIFICATIONS` | 桌面小部件发起提醒通知 | 可选 |
| `READ_EXTERNAL_STORAGE` | 读取导入的笔记与备份文件 | 可选 |
| `WRITE_EXTERNAL_STORAGE` | 导出笔记、密码与备份文件 | 可选 |
| `VIBRATE` | 计算与交互的触感反馈 | 可选 |
| `USE_FINGERPRINT` | 笔记、密码箱与自律模块的指纹解锁 | 可选 |
| `READ_SMS` | 短信模拟器读取本机短信记录 | 可选 |
| `WRITE_SMS` | 短信模拟器写入演示短信 | 可选 |
| `RECEIVE_SMS` | 作为默认短信应用接收短信 | 可选 |
| `SEND_SMS` | 作为默认短信应用发送短信 | 可选 |
| `WRITE_CALL_LOG` | 短信模拟器写入演示通话记录 | 可选 |

> 应用**未申请** `INTERNET` 权限：所有计算与数据都只在本机完成，没有云同步，也没有埋点上报。

## 项目结构

```text
TradingGML/
├── app/
│   ├── build.gradle.kts                 # 模块构建配置
│   └── src/main/
│       ├── AndroidManifest.xml          # 组件与权限声明
│       ├── java/tz/yx/gml/
│       │   ├── homefrag/                 # 主页、5 个交易计算器、自律系统
│       │   │   ├── MainActivity.kt        # 入口、Tab 导航、设置面板
│       │   │   ├── MainPagerAdapter.kt
│       │   │   ├── ProfitFragment.kt      # CFD 收益
│       │   │   ├── RiskFragment.kt        # 利率转换
│       │   │   ├── vixFragment.kt         # 财务波动率
│       │   │   ├── stockFragment.kt       # ETF 补仓
│       │   │   ├── foreverFragment.kt     # 永久投资组合
│       │   │   └── YxActivity.kt          # 莹钞钱包 / 基本法
│       │   ├── note/                     # Markdown 笔记
│       │   ├── passwd/                   # 密码管理、数据模型与导出
│       │   ├── plugins/                  # 飞行小鸟、短信模拟
│       │   ├── sms/                      # 短信/彩信收发服务
│       │   ├── utils/                    # 数据导入导出、指纹管理
│       │   └── MyNightWidgetProvider.kt  # 桌面小部件
│       └── res/                          # 布局、图片、主题与字符串
├── gradle/libs.versions.toml             # 依赖版本目录
├── docs/screenshots/                     # README 截图
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

## 隐私与数据

- **零联网**：清单中没有网络权限，计算结果与记录无法离开设备。
- **本地存储**：笔记、密码、账本都写入应用私有目录，卸载即会清除。
- **指纹保护**：笔记、密码箱与自律模块可分别开启生物识别解锁，开关即用。
- **可控备份**：导出为带时间戳的 JSON 文件并保存到 Downloads，位置完全由你掌握。

## 已知限制

- **导出为明文**：JSON 备份不加密，且写入公共下载目录，请自行加密保管，勿随意外发。
- **导入不做校验**：导入仅按结构反序列化，异常字段会直接导致失败，请先备份再恢复。
- **短信能力依赖默认应用**：写入演示短信/通话记录需取得默认短信应用与相应权限。
- **个人模块不具通用性**："莹钞钱包 / 基本法"是作者个人工作流，开源只为保留完整代码。

## 使用须知

- 所有计算器只做**数学推演**，不接入行情、不连接交易所，结果仅供参考，不构成任何投资建议。
- 短信与通话模拟仅在本机写入演示数据，请勿用于伪造他人记录。
- 计算精度受输入与浮点运算限制，实际交易请以券商或交易所数据为准。

## 许可证

本项目基于 [MIT License](LICENSE) 发布，可自由使用、修改与分发，请保留版权声明。

## 联系

- Email：1778607946@qq.com
- Issues：[github.com/LibreGML/TradingGML/issues](https://github.com/LibreGML/TradingGML/issues)

<div align="center">
<sub>Built with Kotlin · Material 3 · No servers, no tracking.</sub>
</div>
