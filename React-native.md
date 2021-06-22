### React-native 入门
#### 背景：
伴随着移动互联网的高速发展，公司间竞争越来越激烈，如何将好想法快速落地、快速试错，成为备受关注的问题。提升研发效率、缩短研发周期，保障产品快速试错并能快速迭代新功能，让新产品新功能以最快的速度同时抵达 Android、iOS 等多端用户。

Android 应用采用 Java 或 Kotlin 编写，iOS 应用采用 Objective-C 或 Swift 编写，Web 端采用 HTML /CSS/JavaScript 编写。当需要开发支持多端的应用，每一端都需要独立研发、测试，一直到上线，以及后续的维护工作，工作量成倍增涨，势必延长研发周期。
为了解决多端独立开发的问题，跨平台技术便应运而生。

React-native是 使用JavaScript作为编程语言，通过中间层转化为原生控件来渲染UI界面的一种跨平台技术。

### ***Learn once, write anywhere.***

#### 1. 环境搭建（macOS系统）

必须安装依赖：Node、Watchman、Xcode 和 CocoaPods。
虽然你可以使用任何编辑器来开发应用（编写 js 代码），但仍然必须安装 Xcode 来获得编译 iOS 应用所需的工具和环境。

推荐使用Homebrew安装 Node Watchman

如果未安装，先安装Homebrew
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
#### 安装 node watchman
brew install node
brew install watchman

#### Watchman 则是由 Facebook 提供的监视文件系统变更的工具。安装此工具可以提高开发时的性能（packager 可以快速捕捉文件的变化从而实现实时刷新）。

#### Yarn 
Yarn 是 Facebook 提供的替代 npm 的工具，可以加速 node 模块的下载

npm install -g yarn

安装完 yarn 之后就可以用 yarn 代替 npm 了，例如用yarn代替npm install命令，用yarn add 某第三方库名代替npm install 某第三方库名。


#### iOS开发工具

Xcode

React Native 目前需要Xcode 12 或更高版本。你可以通过 App Store 或是到Apple 开发者官网上下载。这一步骤会同时安装 Xcode IDE、Xcode 的命令行工具和 iOS 模拟器。

Xcode 的命令行工具

启动 Xcode，并在Xcode | Preferences | Locations菜单中检查一下是否装有某个版本的Command Line Tools。Xcode 的命令行工具中包含一些必须的工具，比如git等。

Cocoapods

sudo gem install cocoapods 或
brew install cocoapods


Android 开发工具
Java Development Kit

brew install adoptopenjdk/openjdk/adoptopenjdk8

React Native 需要 Java Development Kit [JDK] 1.8（暂不支持 1.9 及更高版本，注意 1.8 版本官方也直接称 8 版本）

Tips:
javac -version（请注意是 javac，不是 java）来查看你当前安装的 JDK 版本。

#### 安装Anriod Studio

1. 下载安装Anriod Studio
安装界面中选择"Custom"选项，确保选中了以下几项：
- Android SDK
- Android SDK Platform
- Android Virtual Device
然后点击"Next"来安装选中的组件。

2. 安装Android SDK

Android Studio 默认会安装最新版本的 Android SDK。目前编译 React Native 应用需要的是Android 10 (Q)版本的 SDK（注意 SDK 版本不等于终端系统版本，RN 目前支持 android 4.1 以上设备）。你可以在 Android Studio 的 SDK Manager 中选择安装各版本的 SDK。
你可以在 Android Studio 的欢迎界面中找到 SDK Manager。点击"Configure"，然后就能看到"SDK Manager"。

在 SDK Manager 中选择"SDK Platforms"选项卡，然后在右下角勾选"Show Package Details"。展开Android 10 (Q)选项，确保勾选了下面这些组件

- Android SDK Platform 29
- Intel x86 Atom_64 System Image（官方模拟器镜像文件，使用非官方模拟器不需要安装此组件）

然后点击"SDK Tools"选项卡，同样勾中右下角的"Show Package Details"。展开"Android SDK Build-Tools"选项，确保选中了 React Native 所必须的29.0.2版本。你可以同时安装多个其他版本。
还是在"SDK Tools"选项卡，点击"NDK (Side by side)"，同样勾中右下角的"Show Package Details"，选择20.1.5948944版本。最后再勾选上"Android SDK Command-line Tools (latest)"。
点击"Apply"来下载和安装选中的这些组件。

3. 配置ANRIOD_HOME环境变量
React Native 需要通过环境变量来了解你的 Android SDK 装在什么路径，从而正常进行编译。
具体的做法是把下面的命令加入到 shell 的配置文件中。如果你的 shell 是 zsh，则配置文件为~/.zshrc，如果是 bash 则为~/.bash_profile（可以使用echo $0命令查看你所使用的 shell。）

使用source $HOME/.zshrc命令来使环境变量设置立即生效（否则重启后才生效）。可以使用echo $ANDROID_HOME检查此变量是否已正确设置。

2. 创建一个项目

npx react-native init AwesomeProj

运行
1.进入项目根目录
2.使用命令 npx react-native run-android/run-ios

example:

```
 Run instructions for Android:
    • cd "/Users/xxx/Desktop/AwesomeProj" && npx react-native run-android

  Run instructions for iOS:
    • cd "/Users/xxx/Desktop/AwesomeProj" && npx react-native run-ios
```



参考文档：
[React Native 中文网 搭建开发环境](https://reactnative.cn/docs/environment-setup)