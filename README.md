# Forge
cocos 构建工具

## 职责

> 构建发布产物,比如ipa,apk,hap,以及热更新资源文件,配合Jenkins 或者Teamcity,对接内部分发系统,

### 环境监测
构建不同的产物,需要的环境

### 构建cocos资源

### 生成手机安装包,并签名,上传到下一产线


## 选型
目前使用shell实现,主要一些变量,需要多处编写,处理一些json比较简陋

### node
第一选择,主要是ts和游戏技术栈契合


### python
库比较多

### rust
性能高,想学习下,如果不行还是退回之前的吧


## 环境监测分析
环境监测,主要是构建不同产物

### 1. cocos 相关
cocos 构建依赖于,cocos 引擎,目前不能完全脱离GUI

https://docs.cocos.com/creator/3.8/manual/zh/editor/publish/publish-in-command-line.html
考虑到可能会存在不同的版本,最好提取一个 CocosCreatorV3_8_5 环境变量,构建系统读取环境变量,

```
/Applications/Cocos/Creator/3.8.5/CocosCreator.app/Contents/MacOS/CocosCreator --project ./ --build "platform=android;configPath=./publish/buildConfig/buildConfig_android.json"

```

### 2. ios
环境1 就安装xcode 了,这里先不考虑多版本问题,
然后是证书相关了,可以手动导入,或者调研使用fastlane管理证书和描述文件
### 3. android
这里需要注意切换jdk环境,可能低版本需要jdk8,但是新版本就需要jdk17了,所以电脑会存在多个环境,所以需要添加JDK17_HOME 环境变量,同时可以做常见版本监测查找,比如brew 的安装目录
然后就是jdk,ndk这些了,
### 4. 鸿蒙
打包主要用到鸿蒙的命令行发布,hvigorw
好像对node版本也有要求,所以可以配置,也可以去查找,我这里使用fnm,也可以使用nvm,或者直接指定node版本
然后就是证书的地址,和名称了,如果需要做内部分发,还需要对manifest文件签名,所以需要配置manifest清单文件签名库(jar),如果做内网分发系统,也可以在内网分发系统上生成,这样本系统只需要出包

推荐一个工具
https://github.com/iHongRen/hpack
另外在推荐蒲公英,已经集成了鸿蒙

### 5. 热更新
//TODO


