# Voice Notifier

macOS 菜单栏语音助手。让 Codex、Grok CLI、Claude Code 和 AGY CLI 在完成任务、被中断或需要你回答时，通过 Mac 的系统声音提醒你。

**[下载 Voice Notifier 2.1.0 测试版（ZIP）](https://github.com/marvinzhang023-ui/voice-notifier/releases/download/v2.1.0/Voice-Notifier-2.1.0-macOS-universal.zip)** · [校验文件](https://github.com/marvinzhang023-ui/voice-notifier/releases/download/v2.1.0/SHA256SUMS.txt) · [所有版本](https://github.com/marvinzhang023-ui/voice-notifier/releases)

适用于 macOS 14 或更高版本，包含 Apple 芯片和 Intel 两种架构。中文界面、可编辑的英文播报模板，无需安装 Python。这里只分发应用和使用说明。

> **首次打开前请阅读**  
> 本测试版仅有本地签名，未使用 Apple Developer ID 签名，也未通过 Apple 公证。macOS 的默认安全检查会拦截此版本。请先核对来源和校验值，参阅 [Apple 关于安全打开 App 的指引](https://support.apple.com/zh-cn/102445)。若设备策略不允许，或出现有害软件或损坏警告，请停止安装。请勿关闭系统安全保护。

## 开始使用

1. 下载上面的 ZIP，解压后将 **Voice Notifier.app** 拖到「应用程序」。请使用发布附件，GitHub 自动生成的 Source code 压缩包不含 App。
2. 打开 App，在「接入管理」给已安装的客户端点「接入」。重启相应客户端或会话，按客户端提示检查命令。
3. 在「播报规则」里试听，随后让客户端完成一个小任务，验证是否收到提醒。可修改称呼、音量、语速、项目读音和各类播报文案。
4. 单击菜单栏波形图标切换自动播报，右键打开设置。退出菜单栏后，已接入的客户端仍按保存的设置工作。

## 事件与隐私

| 客户端 | 任务完成 | 需要回答 | 用户中断 | 授权提醒 |
| --- | --- | --- | --- | --- |
| Codex | ✓ | ✓ | ✓ | 使用客户端提示 |
| Grok CLI | ✓ | ✓ | ✓ | ✓ |
| Claude Code | ✓ | ✓ | ✓ | ✓ |
| AGY CLI | ✓ | ✓ | ✓ | — |

表中列出适配的事件，实际触发取决于客户端版本、默认配置路径、运行权限和事件字段。「已配置」仅表示播报项已写入。请勿为播报放宽客户端安全策略。

App 本地处理事件，不上传对话。语音可能包含项目名称，请留意周围环境。接入时会在对应客户端的配置目录下备份已有文件，备份可能含敏感信息，请勿分享。配置与语音组件保存在 `~/Library/Application Support/Voice Notifier/`。

## 更新与移除

更新时退出菜单栏，替换 App 再打开。卸载前请先在「接入管理」逐项移除，重启对应客户端，再退出并删除 App。详细的配置路径和恢复方法见压缩包内的《安装说明》。
