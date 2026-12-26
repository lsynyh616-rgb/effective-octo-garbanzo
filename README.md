# 三角洲开箱模拟器（Android Studio）

纯离线 Android WebView 粉丝模拟器，仅包含开箱玩法，不连接官方服务器、不使用官方素材或账号。

## 功能
- 四张地图：零号大坝、长弓溪谷、巴克什、航天基地
- 地图分级与不同开箱成本、物资概率
- 单抽、五连、十连
- 虚拟哈夫币、仓库、出售物资、开箱记录
- 本地保存进度（WebView localStorage）

## 构建 APK
1. 使用 Android Studio 打开项目根目录 `DeltaForceLootSimulator`。
2. 等待 Gradle Sync。
3. 选择 **Build > Build Bundle(s) / APK(s) > Build APK(s)**。
4. APK 输出位置：`app/build/outputs/apk/debug/app-debug.apk`。

建议 JDK 17、Android SDK 35。首次构建需要网络下载 Android Gradle Plugin 和 SDK 组件。
