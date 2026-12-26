# NearView 近景助手

**[Release v0.9.3](https://github.com/harleyhhl666/nearview-bluetooth/releases/tag/v0.9.3)** · **[下载完整开发包（含 APK）](https://github.com/harleyhhl666/nearview-bluetooth/releases/download/v0.9.3/nearview-development.zip)** · [仅下载 APK](https://github.com/harleyhhl666/nearview-bluetooth/releases/download/v0.9.3/nearview.apk) · [实验结果](https://github.com/harleyhhl666/nearview-bluetooth/releases/download/v0.9.3/nearview-experiments.zip) · [校验清单](https://github.com/harleyhhl666/nearview-bluetooth/releases/download/v0.9.3/SHA256SUMS.txt)

用 Android 手机模拟眼镜的第一视角，在 Windows 电脑上回答关于眼前场景的问题。手机发送画面和语音，电脑完成识别与推理，再把文字或朗读音频传回手机。两端共用一条经典蓝牙 RFCOMM 连接。

这也是一个计算机网络课程项目。**当照片和语音共用同一条连接，怎样让用户少等一会儿？** 你可以用内置素材复现蓝牙传输实验，无需模型、API 密钥或 USB 调试。

## 第一次运行

准备 Windows 10/11 x64 电脑和 Android 5.0 及以上手机，两端都需支持经典蓝牙。电脑安装 Python 3.11 x64（含 Tk）或 uv，首次安装依赖需要联网。

1. **解压开发包。** 下载上方的 `nearview-development.zip`，完整解压到可写目录。进入含 `安装开发环境.cmd` 的文件夹。GitHub 自动生成的 Source code 压缩包不含 APK。
2. **检查电脑环境。** 依次双击 `安装开发环境.cmd`、`复现检查.cmd`。通过后可看到 50 道视觉题、107 份手机素材和 246 条多帧记录的核对结果。这一步无需手机。
3. **连接手机。** 安装开发包里的 `手机端/近景助手.apk`，在系统蓝牙设置中配对。手机选择电脑，点「等待电脑连接」。电脑双击 `开始联测.cmd`，选择手机并点「连接手机」。等待对时完成，保持手机应用在前台。[拍照与语音操作](开发说明/使用指南.md)

| 接下来想做什么 | 操作 |
| --- | --- |
| 看已有结果 | 解压[实验结果包](https://github.com/harleyhhl666/nearview-bluetooth/releases/download/v0.9.3/nearview-experiments.zip)，直接打开短版或标准版目录中的 `实验摘要.html`，无需安装环境 |
| 跑一次蓝牙实验 | 确保 D 盘可写。两端选本地模型，关闭 Codex 任务。在手机「实验 → 无人值守实验」选择短版，不勾扩展，预算留空。[运行与复核](开发说明/无人值守实验.md) |
| 让手机离线回答问题 | 先在电脑端退出工作台，按下方命令补装模型。重新连接后，在手机「拍照提问」打开相机并提问。[语音与朗读](开发说明/语音与任务.md) |

### 可选的本地问答

在项目目录打开 PowerShell，执行以下命令。首次完整安装额外下载约 1.9 GiB，建议预留 5 GiB。使用在线问答需自行配置服务，画面与问题可能发送至服务商，详见[问答服务设置](开发说明/复现指南.md#选择问答服务)。

```powershell
.\安装开发环境.cmd -Full
.\复现检查.cmd --local
.\开始联测.cmd
```

## 蓝牙实验测到了什么

红米 3 与 Windows 电脑通过一条蓝牙连接完成了标准版的 1,740 条回放。下面选取其中 **120 KiB 图片和 1 秒语音** 的调度对照。以语音结束后再传图为基线，优先发送就绪的语音、同时把未确认的图片数据限制在 4 KiB，带来了两种变化。

| 测量点 | 10 套配对结果的中位差 |
| --- | ---: |
| 手机从松手到收到整轮确认 | 缩短 829.6 ms |
| 电脑从请求开始标记到收到首包语音 | 增加 15.0 ms |

这组实验只计传输时间。另一次开启模型推理的 50 题配对回放中，33 题更早收到回答首字，17 题更晚，首字提前量的中位数为 99.3 ms。[查看实验条件与数据表](开发说明/蓝牙实测/) · [查看 50 题逐题记录](联测记录/20261219-230239-413300-配对逐题.csv)

## 从哪里读代码

| 目录 | 内容 |
| --- | --- |
| [手机端](手机端/) · [电脑端](电脑端/) | Android 采集与发送、Windows 接收与问答。[沿一次请求读源码](开发说明/开发指南.md#一次请求经过哪些文件) |
| [实验](实验/) · [测试](测试/) | 实验排期、统计与绘图，Python 测试和 Java 回环验证 |
| [配置](配置/) · [工具](工具/) | 依赖清单、原始排期表、辅助脚本 |
| [视觉测试](视觉测试/) · [联测记录](联测记录/) | 合成题库、逐题判分、已公开的蓝牙对照数据 |
| [开发说明](开发说明/) | [环境与排错](开发说明/复现指南.md) · [源码构建与测试](开发说明/开发指南.md) · [传输与压缩](开发说明/压缩实验.md) |

本仓库基于[合作项目](https://github.com/hga-jscs/nearview-bluetooth)整理。`main` 使用整理后的目录，三个常用入口仍在根目录。需要完全相同的发布版布局时，请使用 [v0.9.3 源码](https://github.com/harleyhhl666/nearview-bluetooth/tree/v0.9.3)或[完整开发包](https://github.com/harleyhhl666/nearview-bluetooth/releases/tag/v0.9.3)。
