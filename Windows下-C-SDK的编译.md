本指南使用 Visual Studio 2017 Community 的版本。操作系统 Windows 10。

首先我们把下面两个项目 clone 到本地。

```
git clone https://github.com/qiniu/c-sdk.git
git clone https://github.com/qiniu/c-sdk-wdeps.git
```
![git-clone](http://devtools.qiniu.com/c-sdk-git-clone-projects.png)

上面是 c-sdk 的源码，下面是 c-sdk 编译需要的依赖库，包括 openssl 和 libcurl 两个库。这两个库如果你自己能找到也可以用自己的。

然后打开 qiniu/qiniu.sln 文件，注意设置其中的系统SDK的 Include 和 Lib 目录。

![include-lib](http://devtools.qiniu.com/c-sdk-add-windows-sdk-include-library-path.png)

然后编译即可。