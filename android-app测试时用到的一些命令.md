## 获取app的activity命令：
1. aapt d badging xxxx.apk|findstr "package launchable-activity"（获取起始的activity）    aapt命令在sdk\build-tools\androidxx目录下   xxx.apk需要放到该目录下

2. adb shell "dumpsys window | grep mCurrentFocus"（获取当前的activity）

3. adb logcat > D:/log.txt   （获取日志，路径自定）