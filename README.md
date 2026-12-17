# 紫禁风云

一款离线可玩的宫廷文字冒险游戏，附 Android WebView 外壳。

## 玩法

- 13 段主线剧情，包含多项需要线索、物品或好感度解锁的选择。
- 从殿选初见、复选问答开局，选择才艺与应答方式，留下不同的初始声望和关系。
- 声望、圣眷、安康、心计、银两与人物关系会影响后续局势和结局。
- 九处宫廷地点可探索；每项探索由玩家选择具体结果。剧情选择与探索共用每日 3 点行动点，耗尽后歇息进入新的一日。
- 手机界面分为剧情、地图、人物、行囊与宫志页面，不再把所有内容堆在同一长页。
- 每局随机生成初始属性与命格特质，不同出身会带来额外加成。
- 自动存档保存在当前设备；重新选择出身可开启不同路线。
- 游戏内容随 Android APK 一同打包，不需要联网。

## 获取 APK

每次更新 `main` 分支后，GitHub Actions 会构建可安装的 Android APK。在仓库的 **Actions → Build Android APK** 页面下载 `zijin-fengyun-android-apk` 工件；带 `v` 前缀的版本标签还会自动发布到 GitHub Releases。此 APK 使用 Android debug 签名，可直接侧载安装。

## 本地构建

需要 Java 17、Gradle 8.9 和 Android SDK 35：

```sh
gradle --no-daemon :app:assembleDebug
```

输出文件：`app/build/outputs/apk/debug/app-debug.apk`。
