1. 下载代码到本地：

```
git clone https://github.com/qiniu/c-sdk
```

2. 该项目依赖`curl`和`openssl`库，在Mac下面，`curl`的库包含在XCode的SDK中，其`include`的路径是`/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/curl`，其`lib`的路径是`/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/lib`。而`openssl`则需要通过`brew install openssl`来安装。当然在安装之前可以使用`brew list openssl`查看下是否系统已有相关的库：
```
$ brew list openssl                                                                                                                                                                                                                           
/usr/local/Cellar/openssl/1.0.2k/bin/c_rehash
/usr/local/Cellar/openssl/1.0.2k/bin/openssl
/usr/local/Cellar/openssl/1.0.2k/include/openssl/ (75 files)
/usr/local/Cellar/openssl/1.0.2k/lib/libcrypto.1.0.0.dylib
/usr/local/Cellar/openssl/1.0.2k/lib/libssl.1.0.0.dylib
/usr/local/Cellar/openssl/1.0.2k/lib/engines/ (12 files)
/usr/local/Cellar/openssl/1.0.2k/lib/pkgconfig/ (3 files)
/usr/local/Cellar/openssl/1.0.2k/lib/ (4 other files)
/usr/local/Cellar/openssl/1.0.2k/share/man/ (1592 files)
```