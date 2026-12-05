<div align="center">

<h1>江枫 Ultra</h1>

<p><strong>基于 KernelSU Next 深度定制的 Root 管理器</strong></p >

<p>
  <a href=" ">
    < img alt="version" src="https://img.shields.io/badge/version-v3.4.2--ultra.1-D9481F?style=flat-square">
  </a >
  < img alt="base" src="https://img.shields.io/badge/base-KernelSU%20Next%20v3.4.2-111111?style=flat-square">
  < img alt="platform" src="https://img.shields.io/badge/Android-14%20~%2017-3DDC84?style=flat-square&logo=android&logoColor=white">
  < img alt="arch" src="https://img.shields.io/badge/ABI-arm64--v8a-555555?style=flat-square">
  < img alt="license" src="https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square">
</p >

</div>

> **江枫 Ultra 不是简单换个皮肤的 KernelSU。**  
> 它把管理器的视觉、交互和内核侧证书校验一起重做：界面走「暖纸 / 墨黑 / 朱红」的工程纸风格，内核侧使用专属签名的 LKM；即使再安装 stock KernelSU Next，也无法接管已经加载的江枫 LKM。

---

## ✨ 项目简介

**江枫 Ultra** 是一个基于 [KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next) 深度定制的 Android Root 管理器，内置「墨线 INKLINE」界面、四分支 GKI LKM 自动适配和专属证书校验。

---

## 🖋 核心亮点

### 墨线 INKLINE：简洁、克制、有辨识度

- **暖纸 / 墨黑 / AMOLED 纯黑** 三套主题，全局禁用动态取色。
- **32dp 极淡工程网格**，0–4dp 直角体系，纯平卡片；没有毛玻璃，也没有渐变光晕。
- **衬线中文标题 + 等宽英文遥测标签**，只用一抹朱红 `#D9481F` 作为信号色。
- 首页是一块可点击的墨黑控制台：连接状态、版本、安装 / 修补入口都在这里。
- 启动页保留「欢迎您使用江枫 Ultra」，顶部 INKLINE 灵动岛会在模块安装、卸载、启停和设置开关时给出反馈。
- 底栏 **四项常驻**：首页 / 超级用户 / 模块 / 设置；普通页面滚动时也不隐藏。
- 首页 `05 / 快捷重启`：重启、软重启、Recovery、Bootloader、Download、EDL 一页直达。
- 首页、设置、SuperUser、模块、安装、刷写、备份还原等页面，全部使用同一套页头、卡片、圆角和字体。

### ✈️ 纸飞机频道

- 首页快捷入口新增「纸飞机频道」，点击即可直达 Telegram 更新与反馈频道。
- 不额外占用底栏，保持四项导航干净。
- 频道地址：<https://t.me/jiangfengdw>

### 🛡 专属证书 + 四分支 LKM

- 管理器使用独立 release 签名，证书 SHA-256：

  `4a082e8219e5e7b95342ce5b1324274d039089c7df33a28614c5179936311e85`

- 四个 6.x GKI 分支的 LKM 全部随 APK 分发，进入安装页后按当前 KMI **自动选择**，不需要手动找 `.ko`。
- 每个 LKM 只改了管理器证书的长度与哈希常量：内核只认江枫 Ultra，stock KernelSU Next 识别不了。
- 没载入专属 LKM 时，「下一步」会被保护闸拦住，避免误把 stock 证书写进 `init_boot`。

---

## 🚀 功能特性

- **KernelSU Next 核心能力**：Root 授权管理、模块安装 / 卸载 / 启停、模块仓库、App Profile、备份还原、应用锁、SuLog、自定义。
- **内置更新检测**：设置页可直接检查新版本。
- **安装 / 修补一体化**：首页控制台整块可点，选择 `init_boot.img` 后走 `boot-patch` 流程。
- **多 KMI 自动适配**：`android14-6.1` / `android15-6.6` / `android16-6.12` / `android17-6.18`。
- **INKLINE 组件统一**：所有主要页面共享同一套设计语言，不会出现“官方页面”和“插件页面”的割裂感。
- **轻量入口**：底栏四项 + 首页快捷入口，常用功能一眼能找到。

### 📦 内置 LKM 一览

| KMI | 适用内核 | 文件 | 大小 | 状态 |
|---|---|---|---|---|
| `android14-6.1` | Android 14 / GKI 6.1.x | `jiangfeng_android14-6.1_kernelsu.ko` | 541,472 B | 已实机验证 |
| `android15-6.6` | Android 15 / GKI 6.6.x | `jiangfeng_android15-6.6_kernelsu.ko` | 435,208 B | 已打包校验 |
| `android16-6.12` | Android 16 / GKI 6.12.x | `jiangfeng_android16-6.12_kernelsu.ko` | 500,656 B | 已打包校验 |
| `android17-6.18` | Android 17 / GKI 6.18.x | `jiangfeng_android17-6.18_kernelsu.ko` | 473,552 B | 已打包校验 |

> 管理器通过 `ksud boot-info current-kmi` 读取当前 KMI，自动从 APK `assets/` 里选择对应 KO。读取失败时可手动上传。

---

## 📥 下载与安装

### 下载

- **Releases 下载页**：<https://github.com/jiangfengcdsdw/JiangFeng-Ultra/releases>
- 当前版本：`v3.4.2-ultra.1`（versionCode `33401`）
- Release 附件同时提供 `SHA256SUMS.txt`，下载后可自行校验。

| 包 | 包名 | 大小 | 说明 |
|---|---|---|---|
| 中性包（推荐） | `com.cyanlite.toolbox` | 11,299,196 B | 当前成品，四项底栏 + 纸飞机频道 |

> 内核对管理器的识别按证书，不按包名。如果你的内核写死了 `KSU_MANAGER_PACKAGE`，请用同一源码改成对应包名后再构建。

### 安装步骤

1. 备份当前 `boot` / `init_boot` 与重要数据，确认机型、内核分支、KMI 匹配。
2. 安装江枫 Ultra。
3. 首页点整块「等待内核」进入安装页，选择当前槽位的 `init_boot.img`。
4. 确认页面已自动载入与当前 KMI 匹配的「江枫专属 LKM」。
5. 点「下一步」执行修补，用 fastboot 把生成镜像刷回 `init_boot`，重启。
6. 首页状态从「等待内核」变为「正在运行中」。

> ⚠️ **刷机有风险。** 首次使用必须配合带江枫证书的 LKM / 内核；直接用 stock KernelSU Next 修补，写入的是默认证书 LKM，管理器不会被识别。

---

## 💬 交流与反馈

| 渠道 | 链接 |
|---|---|
| 📦 Releases | <https://github.com/jiangfengcdsdw/JiangFeng-Ultra/releases> |
| ✈️ Telegram 频道 | <https://t.me/jiangfengdw> |
| 🐛 提交 Bug / 建议 | <https://github.com/jiangfengcdsdw/JiangFeng-Ultra/issues> |

> Telegram 在国内网络下需自备网络环境；GitHub Releases 作为默认下载入口。

提问时请附上：机型、ROM、Android 版本、内核版本、KMI、管理器版本、复现步骤和相关日志。

---

## 🙏 致谢

- 项目基于 [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) v3.4.2 修改，感谢上游作者与所有贡献者。
- 感谢 [KernelSU](https://github.com/tiann/KernelSU)、[Magisk](https://github.com/topjohnwu/Magisk)、[Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext)、SusFS 等开源项目提供的思路与基础设施。
- 保留上游 **GPL-3.0** 许可证与版权声明；二次分发请同样开源。

---

## 📄 许可证与免责声明

- 本项目遵循 **GPL-3.0**，详见仓库 [`LICENSE`](LICENSE)。
- 本包为个人定制版本，不提供任何担保。刷机、改内核、改分区均可能导致变砖或数据丢失，风险自负。
- 请遵守当地法律法规与开源许可证，不要将本项目用于欺诈、侵害他人设备或绕过安全控制等场景。

---

<p align="center">
  <b>江枫 Ultra</b> · 墨线 INKLINE · Root System Console<br>
  <sub>如果这个项目对你有帮助，欢迎点一个 ⭐ Star 支持一下。</sub>
</p >
