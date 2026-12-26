# 语音桥发布仓库

语音桥（VoiceBridge）的发布 / 在线更新仓库：可用插件、电脑端更新包、手机端安装包和更新清单统一放这里；本仓库只放发布产物，不放源码、密钥或签名证书。

- 插件索引：`index.json`，插件包：`packages/<插件id>-<平台>-<版本>.zip`
- 电脑端更新清单：`updates/pc.json`，程序包：`releases/pc/voice-bridge-pc-<版本>-<sha前8位>.zip`
- 手机端更新清单：`updates/android.json`，安装包：`releases/android/voice-bridge-android-<版本>-<sha前8位>.apk`
- 发布文件名带内容哈希，且客户端读取 JSON 清单时自动加时间参数，避免镜像/CDN 旧缓存导致校验失败

## 下载地址与镜像顺序

GitHub 源地址：

```
https://raw.githubusercontent.com/xuezhiqilin-jpg/voice-bridge-plugins/main/
```

客户端优先走镜像，失败逐级降级，GitHub 源地址永远最后：

1. `https://gh-proxy.com/<GitHub 源地址>`
2. `https://ghfast.top/<GitHub 源地址>`
3. `<GitHub 源地址>`

例如索引：`https://gh-proxy.com/https://raw.githubusercontent.com/xuezhiqilin-jpg/voice-bridge-plugins/main/index.json`
