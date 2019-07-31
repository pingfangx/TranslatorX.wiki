# 汉化不生效
请按照 [使用方法] 检查是否正确

常见原因
1. 没有将汉化包放到 lib 目录（比如错放在 bin）  
请检查所放目录中是否有 resources_en.jar
0. 汉化包未正常下载（从 github 下载的大小可能不正确）  
请检查下载的汉化包大小是否正常，是否可以作为压缩包正常解压
0. 当前语言环境不是中文（zh_CN）  
请打开软件，选择 Help → Edit Custom VM Options...  
加上两行  
    -Duser.language=zh  
    -Duser.region=CN  
然后重启软件


# 设置打不开
系统原本的 resources_en.jar 被损坏，请重新安装恢复该 jar 包，按正确 [使用方法] 重新使用汉化包。

常见原因
* 不需要将汉化包内容解压到 resources_en.jar 中（这是通常网上不正确的汉化包使用方法）
* 不需要重命名替换

# 汉字乱码/中文显示为框框
当前字体不支持中文显示，请到 File → Settings → Appearance & Behavior → Appearance →  
勾选 Override default fonts by (not recommended):
选择 Microsoft YaHei 或者其他显示为框框的中文字体。

# 汉化不完整
使用时会发现有一部分内容仍没有汉化，这是因为部分内容可能：
* 没有从资源中文件中加载(代码写死)
* 从插件资源中加载的(plugins)  
主程序的资源为 resources_en.jar，绝大部分内容已完全汉化，没有汉化的部分即使汉化了，也并不会明显提升程序汉化比例，故没有汉化。

# 图文教程
## ① 选择自己的软件
![选择自己的软件](image/usage-1.png)

## ② 选择并下载对应版本的汉化包  
版本不一致也兼容  
![选择并下载对应版本的汉化包](image/usage-2.png)

## ③ 放到安装路径的 lib 目录中，重启软件即可  
不需要重命名，不需要解压，不需要删除任何 jar 包  
![放到安装路径的 lib 目录中](image/usage-3.png)


[使用方法]: https://www.pingfangx.com/xx/translation/jetbrains/usage (使用方法)