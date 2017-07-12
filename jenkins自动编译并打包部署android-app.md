1. 创建一个自由项目
2. 在源码管理处，配置好github的android项目地址
3. 在构建处，选择Invoke Gradle Script，选择Invoke Gradle，然后在Tasks里填写clean assembleAlphaRelease（Alpha是决定打包的环境，Release是打包的环境的版本）
5. 在构建后的操作里选择Archive the artifacts，填写**/*.apk，这个是关联打包的所有apk

 
 



以上操作前需要先下载gradle，android sdk和jdk，并配置好环境变量
