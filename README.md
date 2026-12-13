# biubiu

一个基于 Android WebView + HTML Canvas 2D 的轻量 FPS 单机练习游戏。

> 当前版本使用 Canvas 2D 绘制场景。仓库中的 `gun.glb`、`hands.glb` 和 `model.glb` 是随项目保存的模型资源，但**当前游戏代码尚未加载这些 GLB 模型**；它们不会自动出现在游戏画面中。

## 功能

- 横屏全屏运行
- 单人练枪场景
- 虚拟摇杆移动、触摸视角控制
- 开火与换弹操作
- 本地 HTML 资源，不依赖游戏页面的外网 CDN

## 项目结构

```text
app/
  src/main/
    java/com/example/fpsgame/MainActivity.kt
    assets/
      index.html
      gun.glb
      hands.glb
      model.glb
.github/workflows/build.yml
```

## 构建 Debug APK

### 环境要求

- Android Studio 或 Android SDK
- JDK 17
- Android Gradle Plugin 8.2.2
- Gradle 8.6

在项目根目录执行：

```bash
gradle --no-daemon assembleDebug
```

APK 输出位置：

```text
app/build/outputs/apk/debug/app-debug.apk
```

也可以在 GitHub 仓库的 **Actions** 页面手动运行 `Build APK` 工作流。成功后，在对应运行记录的 Artifacts 中下载 `biubiu-debug-apk`。

## OPPO / WebView 启动排查

本项目通过 Android System WebView 显示本地 `assets/index.html`。如果启动界面长时间停留在加载页：

1. 更新系统中的 Android System WebView 和 Chrome（具体可更新项取决于设备系统）。
2. 确认 WebView 没有被系统禁用。
3. 使用 Android Studio 的 Logcat 搜索 `BiubiuWeb`，查看 JavaScript 控制台与页面加载错误。
4. 确认 `app/src/main/assets/index.html` 存在于 APK 的 `assets/` 目录。

当前加载进度在页面 `load` 事件或 Android WebView 的页面完成回调后结束，不再只依赖固定的 3 秒计时器。此调整改善加载状态判断，但仍需在真实 OPPO 设备上验证，不能仅凭源码保证所有机型都正常。

## GLB 模型说明

GLB 资源目前尚未接入渲染流程。要在游戏中显示它们，需要引入并配置 glTF/GLB 渲染器（例如经过本地化和版本固定的 Three.js，或原生渲染方案），再实现模型加载、材质、相机和动画逻辑。请在确认模型来源及授权后再分发这些二进制资源。

## 开源许可

本仓库根目录的 MIT `LICENSE` 适用于项目源码。`app/src/main/assets/*.glb` 等第三方资源不自动包含在该许可中；请在确认拥有分发权或取得许可后再公开分发这些资源。
