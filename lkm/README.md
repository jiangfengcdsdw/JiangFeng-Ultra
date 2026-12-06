# 江枫 Ultra · 云端 LKM 清单

客户端安装页会先用 `uname -r` 向下面两个地址请求 `lkm/index.json`：

- `https://cdn.jsdelivr.net/gh/jiangfengcdsdw/JiangFeng-Ultra@main/lkm/index.json`
- `https://raw.githubusercontent.com/jiangfengcdsdw/JiangFeng-Ultra/main/lkm/index.json`

匹配顺序：先找 `kernel` 与设备 `uname -r` 完全一致的条目；没有就找同 KMI 的 `"kernel": "*"` 通用条目；都没有或下载失败，回退到 APK 内置的 6.1 / 6.6 / 6.12 / 6.18 大类。

`"kernel": "*"` 条目用于给同一 KMI 的所有 6.x 用户统一下发通用 ko，后续只更新服务器文件即可，不必发新版 APK；精确条目用于给某个具体内核版本单独投喂。

## 上传方法

把本目录整个 `lkm/` 放到仓库根目录，提交并推送：

```bash
git add lkm
git commit -m "Add LKM cloud index"
git push
```

推送后 jsDelivr 首次可能有几分钟缓存，GitHub raw 立即可用。

## 新增一个内核版本

1. 用目标内核源码编译出 `kernelsu.ko`；
2. 计算 SHA-256；
3. 把 ko 放进 `lkm/`；
4. 在 `index.json` 的 `entries` 增加：

```json
{
  "kernel": "6.1.112-android14-11-g75d944e80501-d740000000",
  "kmi": "android14-6.1",
  "url": "https://cdn.jsdelivr.net/gh/jiangfengcdsdw/JiangFeng-Ultra@main/lkm/你的文件名.ko",
  "fallbackUrl": "https://raw.githubusercontent.com/jiangfengcdsdw/JiangFeng-Ultra/main/lkm/你的文件名.ko",
  "sha256": "这里填小写 sha256"
}
```

`kernel` 必须和目标设备 `uname -r` 的完整输出一致。只写 `6.1` 不会命中，因为客户端是按完整版本精确匹配的。
