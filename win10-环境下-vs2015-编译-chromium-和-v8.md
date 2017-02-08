##前言
身为一个前端，必须对页面的加载渲染机制和js的执行机制有深入的了解，而了解的最好方式莫过于深入浏览器js引擎内部。本文即是深入了解浏览器和js引擎的第一步，编译chromium和v8。目前网上有很多介绍如何编译chromuim和v8的文章，不过大多比较老，不太适合最新版本，因为谷歌的代码管理和编译工具一直在发生变化，由svn到git， 编译则变为ninja。为了让更多的前端可以更顺利的编译它们，特将最新（2017-2-6）的编译过程分享出来。

参考网址 [https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#Faster-builds](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md#Faster-builds)

##准备

+ 必要准备：
++ 科学上网方式（vpn）
++ git
++ vs2015，为了编译chromium 必须选择win10sdk 且必须为最新版，如果安装的vs2015版本不够新，可以去微软官网下载win10sdk独立安装包

+ 建议准备
++ 带ssd的高性能电脑，否则你会体验到什么是卡以及不停的崩溃

##步骤
+ 下载[depot_tools](https://storage.googleapis.com/chrome-infra/depot_tools.zip),解压至任意目录，不能直接拖拽且存放路径不能有空格

+ 将depot_tools 解压目录添加至环境变量：追加至path

+ mkdir chromium && cd chromium 或 mkdir v8 && cd v8

+ fetch chromium 或 fetch v8, 若中断运行 gclient sync 即可（此步骤需等待源码下载耗时略长，取决于网速，可睡觉时进行）

+ 代码下载完毕 cd src

+ 生成chromium解决方案 则 gn gen --ide=vs --filters=//chrome out  （--filters 过滤编译项目，否则解决方案会更大）
+ 生成v8解决方案 gn gen --ide=vs out

+ 编译chromium ninja -C out\Default chrome (此步骤耗时略长取决与电脑性能，2h-6h左右） 
+ 编译v8 ninja -C out（耗时十几分钟至几十分钟）

+ vs调试， 此时解决方案及编译以及完成，可以打开vs进行调试，运行生成好的chrome 在vs里面选择调试->附加至进程选中所有的chrome进程即可， 注意选项不要为自动 而是本机代码

至此所有步骤都完成，可以进行打断点等代码研究了