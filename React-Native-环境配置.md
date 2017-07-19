## 如果没安装react则需要先安装
>如果没有xcode先安装xcode以及java jdk
* 1 安装brew：ruby -e “$(curl –insecure -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)”
* 2 安装node：brew install node
* 3 安装Watchman：brew install watchman (Watchman是由Facebook提供的监视文件系统变更的工具。安装此工具可以提高开发时的性能,packager可以快速捕捉文件的变化从而实现实时刷新）,验证是否成功 watchman -v
* 4 安装flow：brew install flow (Flow是一个静态的JS类型检查工具。译注：你在很多示例中看到的奇奇怪怪的冒号问号，以及方法参数中像类型一样的写法，都是属于这个flow工具的语法。这一语法并不属于ES标准，只是Facebook自家的代码规范。所以新手可以直接跳过（即不需要安装这一工具，也不建议去费力学习flow相关语法)
* 5 安装react和yarn：npm install -g yarn react-native-cli
* 6 安装开发工具atom，https://atom.io/  然后命令 apm install nuclide

## 运行App
* 1 命令行进入到项目根目录，运行npm install 安装react native相关包 node_modules.
* 2 运行当前nodejs,npm start
* 3 运行iOS react-native run-ios,运行Android react-native run-android

>windows 环境安装参考http://blog.csdn.net/u011068702/article/details/49448043
