<div align="center">
  <img src="icon.png" width="120" alt="江枫 Ultra">
  <h1>江枫 Ultra</h1>
  <p><strong>基于 KernelSU Next 深度定制的 Root 管理器</strong></p>
  <p>Pulse UI · 玻璃 Dock · 1000 句随机语录 · 四分支 LKM</p>
  <p>
    <a href="https://github.com/jiangfengcdsdw/JiangFeng-Ultra/releases"><img src="https://img.shields.io/github/v/release/jiangfengcdsdw/JiangFeng-Ultra?style=flat-square" alt="Release"></a>
    <img src="https://img.shields.io/badge/Android-14%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android">
    <img src="https://img.shields.io/badge/License-GPL--3.0-blue?style=flat-square" alt="License">
  </p>
</div>

> **江枫 Ultra 不是简单换个皮肤的 KernelSU。**  
> 它把管理器的视觉、交互和内核侧证书校验一起重做：界面换成柔光渐变、玻璃 Dock 和圆角卡片的 **Pulse UI**；内核侧使用专属签名的 LKM。即使再安装 stock KernelSU Next，也无法接管已经加载的江枫 LKM。

---

## 📸 界面

| 横屏首页 | 竖屏首页 |
|---|---|
| <img src="pulse-home-landscape.png" alt="横屏首页"> | <img src="pulse-home-portrait.png" alt="竖屏首页"> |

<p align="center">
  <img src="pulse-home-light.png" width="46%" alt="浅色首页">
</p>

首页是一块可点击的「内核已连接」状态卡：设备名称、内核版本、Android 版本、管理器版本都在这里；卡片内还有一条每次启动随机抽取的语录，单行显示、按字数自动缩放。

---

## ✨ Pulse UI

- **柔光渐变 + 圆角卡片**：暖白底色、低饱和渐变、轻阴影，不再是墨线/直角/工程网格。
- **玻璃底部 Dock**：首页 / 超级用户 / 模块 / 设置四个入口独立玻璃层，带高斯模糊和轻高光；默认点亮，设置里可以切换。
- **平板横屏双栏**：首页左右两栏等宽，板块底边对齐，横屏不再把内容挤在中间一条。
- **1000 句本地语录**：200 个主题句 × 5 个收束句，每次打开随机选一句；不能手动刷新，保持开屏的仪式感。
- **状态文案**：启动页「欢迎您成为下一个 Ultra VIP！」；开机品牌 `JiangFengUltra`；未获取权限时显示「无权限」；右上角显示 QQ `3673137988`；进行中状态右侧补上 `LKM` 标识。
- **安装 / 修补一体化**：首页状态卡整块可点，选择 `init_boot.img` 后走 `boot-patch` 流程；修补产物文件名统一为 `jiangfeng...img`。
- **LKM 选择**：按当前 KMI 自动匹配；自动读取失败时可以手动选择 `.ko`，并按 `6.1 可用 / 6.6 可用 / 6.12 可用 / 6.18 可用` 分类展示。
- **更新检测**：设置页「检查更新」直接读取 GitHub Releases；旧版本用户能收到新版本提示。
- **纸飞机频道**：首页快捷入口直达 Telegram 更新与反馈频道。

---

## 🛡 专属证书 + 四分支 LKM

管理器使用独立 release 签名，证书 SHA-256：

```text
4a082e8219e5e7b95342ce5b1324274d039089c7df33a28614c5179936311e85
```

四个 6.x GKI 分支的 LKM 随 APK 分发，进入安装页后按当前 KMI 自动选择：

| KMI | 适用内核 | 文件 | 大小 | 状态 |
|---|---|---|---|---|
| `android14-6.1` | Android 14 / GKI 6.1.x | `jiangfeng_android14-6.1_kernelsu.ko` | 541,472 B | 已实机验证 |
| `android15-6.6` | Android 15 / GKI 6.6.x | `jiangfeng_android15-6.6_kernelsu.ko` | 435,208 B | 已打包校验 |
| `android16-6.12` | Android 16 / GKI 6.12.x | `jiangfeng_android16-6.12_kernelsu.ko` | 500,656 B | 已打包校验 |
| `android17-6.18` | Android 17 / GKI 6.18.x | `jiangfeng_android17-6.18_kernelsu.ko` | 473,552 B | 已打包校验 |

> 每个 LKM 只改了管理器证书的长度与哈希常量：内核只认江枫 Ultra，stock KernelSU Next 识别不了。没载入专属 LKM 时，「下一步」会被保护闸拦住。

---

## 📥 下载与安装

- **Releases 下载页**：<https://github.com/jiangfengcdsdw/JiangFeng-Ultra/releases>
- 当前版本：`v3.4.2-ultra.9`（versionCode `33409`）
- 包名：`com.cyanlite.toolbox`（LKM 识别的管理器包名；不要改成 `com.rifsxd.ksunext`，否则会显示“等待内核/离线”）

### 安装步骤

1. 备份当前 `boot` / `init_boot` 与重要数据，确认机型、内核分支、KMI 匹配。
2. 安装江枫 Ultra。
3. 首页点整块「内核已连接 / 无权限」进入安装页，选择当前槽位的 `init_boot.img`。
4. 确认页面已自动载入与当前 KMI 匹配的「江枫专属 LKM」。
5. 点「下一步」执行修补，用 fastboot 把生成镜像刷回 `init_boot`，重启。
6. 首页状态变为「内核已连接」，即接管完成。

> ⚠️ **刷机有风险。** 首次使用必须配合带江枫证书的 LKM / 内核；直接用 stock KernelSU Next 修补，写入的是默认证书 LKM，管理器不会被识别。

---

## 💬 交流与反馈

| 渠道 | 链接 |
|---|---|
| 📦 Releases | <https://github.com/jiangfengcdsdw/JiangFeng-Ultra/releases> |
| ✈️ Telegram 频道 | <https://t.me/jiangfengdw> |
| 🐛 提交 Bug / 建议 | <https://github.com/jiangfengcdsdw/JiangFeng-Ultra/issues> |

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

<p align="center">
  <b>江枫 Ultra</b> · Pulse UI · Personal Root Console<br>
  <sub>如果这个项目对你有帮助，欢迎点一个 ⭐ Star 支持一下。</sub>
</p>

