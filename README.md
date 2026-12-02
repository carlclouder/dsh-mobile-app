<div align="center">

<img src="docs/icon-preview.png" width="88" alt="DSH Mobile 冰蓝铠甲鲸鱼图标">

# 📱 DSH Mobile · DSH 安卓客户端

### 电脑上的会话，手机上接着聊。

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 的安卓客户端。<br>
离开电脑后，用手机继续看会话、发消息、回答提问和审批。通过 Tailscale 私有网络连回自己的宿主，模型仍在宿主侧运行。

<br>

![版本 0.1.223](https://img.shields.io/badge/version-v0.1.223-ffd34f?style=for-the-badge&labelColor=0b1024)
![Android 8.0 及以上](https://img.shields.io/badge/Android-8.0%2B-7ff3ff?style=for-the-badge&labelColor=0b1024)
![Tailscale 私有网络](https://img.shields.io/badge/Network-Tailscale-9cf0bf?style=for-the-badge&labelColor=0b1024)
![MIT 许可证](https://img.shields.io/badge/License-MIT-d0a8ff?style=for-the-badge&labelColor=0b1024)

**[📦 下载 APK](release/DSH-Mobile-release-v0.1.223.apk)** ·
**[🎬 看界面](#preview)** ·
**[🎭 看使用场景](#cases)** ·
**[⚡ 安装与连接](#quickstart)** ·
**[📕 功能手册](USAGE.md)**

<br>

<a href="#preview"><img src="docs/screenshots/v0.1.223-session-list-ice.png" width="30%" alt="会话列表，按运行状态分组"> <img src="docs/screenshots/v0.1.223-conversation-ice.png" width="30%" alt="对话页，支持读写会话和处理交互"> <img src="docs/screenshots/v0.1.223-model-picker-aurora.png" width="30%" alt="模型选择页，可选择供应商、模型和思考等级"></a>

**Android 模拟器实拍** · v0.1.223 对应源码 · 演示数据<br>
[核对 APK 的 SHA-256](release/SHA256SUMS) · [查看其他版本](release/)

</div>

<br>

<a id="preview"></a>
<a name="app-界面一览"></a>

## 🎬 App 界面一览

会话、对话和设置展示「冰蓝光幕」，模型选择展示「极光舱」。设置页可切换主题，选择会保留。

| 会话列表 | 对话页 | 模型选择 | 设置 |
| :---: | :---: | :---: | :---: |
| [打开原图](docs/screenshots/v0.1.223-session-list-ice.png) | [打开原图](docs/screenshots/v0.1.223-conversation-ice.png) | [打开原图](docs/screenshots/v0.1.223-model-picker-aurora.png) | [打开原图](docs/screenshots/v0.1.223-settings-ice.png) |

<details>
<summary><b>⚙️ 展开设置页实拍</b></summary>

<img src="docs/screenshots/v0.1.223-settings-ice.png" width="300" alt="DSH Mobile 设置页，包含服务器地址、连接测试和外观设置">

</details>

<br>

<a id="cases"></a>

## 🎭 哪些事可以在手机上接着做？

<details open>
<summary><b>💬 离开电脑，找回刚才那条会话</b></summary>

打开会话列表，按工作区或运行状态定位任务。接着发一条消息，发送内容会立刻在本机回显。宿主支持会话流时，可以看实时思考并展开全文。

</details>

<details>
<summary><b>🔔 任务在等你确认，拿起手机继续处理</b></summary>

从会话里打开待处理的审批或提问，按宿主提供的选项作答。需要后台提醒时，在 Android 授予通知权限，并检查网络和后台运行设置。

</details>

<details>
<summary><b>📋 已经在跑，调整排队的消息或插话</b></summary>

可以修改或删除排队项，也能在本轮中插话。是否生效，以宿主回显为准。

</details>

<br>

<a id="quickstart"></a>
<a name="安装与连接"></a>

## ⚡ 安装与连接

1. 电脑先安装并配置 DSH，确认本地会话能正常使用。安装方法见[上游项目](https://github.com/deepseek-ai/deepseek-harness)。
2. 手机与电脑加入同一 tailnet，并确保访问规则允许手机访问电脑。登录方式不限于邮箱，见 [Tailscale 身份提供商说明](https://tailscale.com/docs/integrations/identity)。
3. 按 [Tailscale 远程访问指南](Tailscale远程访问DSH-安装使用文档.md) 配置 HTTPS 入口与认证。已有部署先检查实际配置，避免覆盖正在使用的服务。
4. 在手机安装 [v0.1.223 APK](release/DSH-Mobile-release-v0.1.223.apk)，可用 [SHA-256](release/SHA256SUMS) 核对。
5. App 设置页填写服务器地址并保存，按系统提示开启通知权限；需要后台通知时，再按设备要求放宽电池限制。
6. 打开真实会话，验证历史可读取、消息能发送、交互能回答。设置页“测试连接”只检查首页可达，不能替代这些验证。

项目沿用 **3080 用于已有生产 DSH、3081 用于隔离测试** 的约定。网关监听端口由部署配置单独指定。切换已有 Tailscale Serve 前需核对实际部署。

<details>
<summary><b>服务器地址、令牌与宿主认证</b></summary>

- 裸地址示例：`https://<机器名>.<tailnet>.ts.net/`。仅在宿主已配置并验证免令牌访问，或 App 已有有效凭证时使用。
- 带令牌链接示例：`https://<机器名>.<tailnet>.ts.net/?token=<令牌>`。App 会尝试换取并保存会话 Cookie，后续请求继续使用该凭证。有效期由宿主决定；令牌已使用或凭证失效时，需从宿主获取新的有效链接。
- 首页可以打开，不代表 API 或 WebSocket 已认证。旧网关认证钩子在新宿主上可能只放行首页；详见[网关兼容说明](docs/dsh-auth-gateway-plugin.md)。

</details>

<br>

<a id="features"></a>
<a name="当前功能与边界"></a>

## 🧭 当前功能与边界

| 功能 | 当前行为 |
| --- | --- |
| 会话列表 | 按跑动中、等你输入、空闲分组，组内按标题排序；支持工作区过滤、重命名、分叉与归档 |
| 空白会话 | 隐藏空白和子代理会话；本机已成功发送消息的会话豁免空白隐藏 |
| 对话 | 本地发送立即回显；运行中约每 2 秒对账已落定历史，不能保证回复正文逐字出现 |
| 发送顺序 | 宿主返回相同请求编号时，不依赖正文或时钟确认本地消息并清除副本，用户消息按历史顺序位于对应回复前；旧宿主缺编号时仍受保守文字与时间匹配限制 |
| 实时思考 | 支持宿主的会话流时，底部单行快速更新最新末行，可展开全文；上滑查看历史时保留位置 |
| 审批与提问 | 显示已有和新增交互；支持选项、补充回答、限时等待及宿主允许的稍后回答；普通消息不会代替交互答案 |
| 排队与插话 | 支持编辑、删除队列项及在运行中插话；最终状态以宿主回显为准 |
| 通知 | 回合完成、审批和提问；依赖 Android 通知权限、后台运行条件及网络 |
| Markdown | 支持表格、图片、链接、代码和列表；图片地址须在设备上可达；Mermaid 显示源码 |
| 选择与复制 | 思考等 Compose 文本可选中；Markdown 正文未开启文本选择，不能统一长按复制所有气泡 |
| 模型选择 | 支持供应商、模型和思考等级，目录依赖宿主接口兼容；详见 [USAGE.md](USAGE.md#模型选择) |
| 外观 | 设置 → 外观：冰蓝光幕（默认）或极光舱；切换后会记住选择 |
| 语音 | 使用设备语音识别服务，识别结果填入输入框，不自动发送 |

详细操作见 [USAGE.md](USAGE.md)。

<br>

<a id="faq"></a>

## ❓ 常见问题

<details>
<summary><b>设置页说连接成功，为什么还是发不了消息？</b></summary>

先打开一个真实会话，分别试读历史、发消息和回答交互。设置页的测试只访问首页。若首页正常但会话不可用，按远程访问指南分别检查宿主、认证和实时连接。

</details>

<details>
<summary><b>为什么回复正文没有逐字出现？</b></summary>

正文依靠已落定历史对账。宿主支持会话流时，可在底部观察实时思考，展开后查看全文。

</details>

<details>
<summary><b>为什么 APK 覆盖安装失败？</b></summary>

先核对旧版与新版的签名。Android 只接受签名相符的覆盖安装，卸载旧版会清除本地设置和凭证。

</details>

<br>

<a id="build"></a>
<a name="本地构建"></a>

## 🛠️ 本地构建

在 Windows PowerShell 中，从项目的 ASCII 路径执行。路径含中文时，可使用指向本仓库的 ASCII 盘符或目录别名；下列命令从当前目录取路径，不依赖固定盘符。

```powershell
powershell -ExecutionPolicy Bypass -File .\tools\setup_build_env.ps1
$projectRoot = (Get-Location).Path
$env:JAVA_HOME = Join-Path $projectRoot '.toolchain\jdk17'
$env:ANDROID_HOME = Join-Path $projectRoot '.toolchain\android-sdk'
$gradle = Join-Path $projectRoot '.toolchain\gradle-8.9\bin\gradle.bat'
& $gradle -p $projectRoot --no-daemon testDebugUnitTest
& $gradle -p $projectRoot --no-daemon assembleDebug
```

安装脚本将 JDK 17、Android SDK 和 Gradle 8.9 放在项目的 `.toolchain/`。当前构建配置使用 AGP 8.6.1、Kotlin 2.0.20、minSdk 26、targetSdk 35。

<details>
<summary><b>发布签名与版本</b></summary>

发布签名读取未入库的 `keystore/keystore.properties`，字段为 `storeFile`、`storePassword`、`keyAlias`、`keyPassword`。`storeFile` 相对项目根目录解析。仅在密钥配置正确时构建正式发布包：

```powershell
& $gradle -p $projectRoot --no-daemon assembleRelease
```

缺少密钥配置时，Release 不会自动使用 Debug 签名，不能把生成文件当作已签名发布包。发布前须验证签名。同一签名通常可覆盖安装；签名不一致不能覆盖，卸载会清除本地设置和凭证。

每次包含 `assemble` 的 Gradle 调用都会递增 `app/version.properties` 中的补丁版本和 `versionCode`，测试任务不会递增。已签名变体的命名产物位于 `app/build/outputs/apk/<变体>/DSH-Mobile-<变体>-v<版本>.apk`。

私有默认地址可放入未入库的 `app/personal.properties`，字段为 `DEFAULT_BASE_URL` 与 `TRUSTED_AUTHORITY`。公共构建默认地址为空，首次使用需填写。

</details>

<br>

<a id="docs"></a>
<a name="文档入口"></a>

## 📚 文档入口与许可证

- [功能使用指南](USAGE.md)
- [Tailscale 安装、端口与分层排障](Tailscale远程访问DSH-安装使用文档.md)
- [当前架构与源码入口](docs/ARCHITECTURE.md)
- [旧版铠甲鲸鱼图标设计（历史记录）](docs/requirements/2026-10-21-铠甲鲸鱼图标.md)
- [网关协议、配置与兼容边界](docs/dsh-auth-gateway-plugin.md)
- [网关源码包说明](tools/dsh-auth-gateway/README.md)
- [历史设计记录](docs/DESIGN.md)
- [开发进度与验证记录](PROGRESS.md#验证记录)

项目按 [MIT 许可证](LICENSE) 发布。

<br>

<div align="center">

**在手机上，打开你刚才的那条会话。**

[下载 APK](release/DSH-Mobile-release-v0.1.223.apk) · [配置连接](#quickstart) · [查看功能手册](USAGE.md)

</div>
