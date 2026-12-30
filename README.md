# AI Buddy 安卓测试版工程

这是 Flutter 跨平台 MVP 工程。当前演示功能：四个底部导航页、角色列表、角色创建表单、聊天界面和本地模拟回复。

## 当前功能边界
- 已实现：界面与本地交互，可添加演示角色、发送消息并看到模拟回复。
- 尚未实现：真实大模型 API、语音识别/合成、照片生成、3D 数字人、口型同步、云端记忆和账号系统。
- 麦克风按钮目前仅切换演示状态，不会录音。

## 自动生成安卓 APK（无需本机安装 Android Studio）
1. 将本工程全部文件上传到你自己的 GitHub 仓库。
2. 在 GitHub 仓库的 **Actions** 页面启用 Actions。
3. 选择 **Build Android APK**，点击 **Run workflow**；也可以推送到 `main` 或 `master` 自动触发。
4. 工作流完成后，打开该次运行页面底部的 **Artifacts**，下载 `ai-buddy-debug-apk`，解压得到 `app-debug.apk`。
5. 将 APK 传到安卓手机安装。首次安装可能需要允许“安装未知应用”。

## 本机编译（已安装 Flutter SDK 和 Android SDK）
在工程根目录运行：
```bash
flutter create --platforms=android --org com.aibuddy.app .
flutter pub get
flutter build apk --debug
```
APK 输出位置：`build/app/outputs/flutter-apk/app-debug.apk`

此包是 debug 测试包，不适合正式上架。真实 AI、语音、照片生成和 3D 数字人仍需后续接入。不要把 AI 服务密钥提交到 GitHub 或放进客户端。
