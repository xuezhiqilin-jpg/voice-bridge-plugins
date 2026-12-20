# 语音桥插件源

语音桥（VoiceBridge）公开的电脑端插件源。主程序和网站安装包不在这里公开。

- 插件索引：`index.json`
- 插件包：`packages/<插件id>-<版本>.zip`

GitHub 源地址（客户端按镜像优先、GitHub 兜底下载）：

```
https://raw.githubusercontent.com/xuezhiqilin-jpg/voice-bridge-plugins/main/index.json
```

## 发布插件

在主项目根目录运行 `python plugin-store\pack.py`，把更新后的 `index.json` 和 `packages/*.zip` 复制到本仓库并推送。