# 江枫 Ultra · 云端 LKM（仅兼容旧版客户端）

> `v3.4.2-ultra.12` 起，管理器已改为与上游 KernelSU-Next 一致：**只自动使用 APK 内置的四个 KMI（6.1 / 6.6 / 6.12 / 6.18）LKM，不再请求云端 `lkm/index.json`**。

本目录保留给仍在使用 `ultra.11` 及更早版本的用户：那些版本的管理器安装页仍会请求下面的地址：

- `https://cdn.jsdelivr.net/gh/jiangfengcdsdw/JiangFeng-Ultra@main/lkm/index.json`
- `https://raw.githubusercontent.com/jiangfengcdsdw/JiangFeng-Ultra/main/lkm/index.json`

`index.json` 里的四个 ko 已全部更新为 **UAPI 7**（与 `ultra.12+` 的内置 LKM 相同，均包含江枫证书哈希），旧版管理器即使命中云端条目，也不会再被旧 UAPI 5 的 ko 覆盖。

新版本用户无需关心本目录；需要某个具体内核的专属 ko 时，请在安装页用「手动选择 .ko 文件」。