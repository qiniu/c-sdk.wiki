1. 下载代码到本地：

```
git clone https://github.com/qiniu/c-sdk
```

2. 该项目依赖`curl`和`openssl`库，在Mac下面，`curl`的库包含在XCode的SDK中，其`include`的路径是

```
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/include/curl
```

其`lib`的路径是

```
/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/lib
```

而`openssl`则需要通过`brew install openssl`来安装。当然在安装之前可以使用`brew list openssl`查看下是否系统已有相关的库：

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

3. 编写Makefile编译代码并构建静态和动态库：

在项目根目录下创建`publish`文件夹，先把各个头文件拷贝过去。

```
INCLUDE_PATH=-Ibase64 -IcJSON -Iqiniu -I/usr/local/Cellar/openssl/1.0.2k/include
LINK_PATH=-L/usr/local/Cellar/openssl/1.0.2k/lib

SOURCE_FILES=\
    b64/b64.c\
    b64/urlsafe_b64.c\
    cJSON/cJSON.c\
    qiniu/auth_mac.c\
    qiniu/base.c\
    qiniu/base_io.c\
    qiniu/cdn.c\
    qiniu/conf.c\
    qiniu/fop.c\
    qiniu/http.c\
    qiniu/io.c\
    qiniu/qetag.c\
    qiniu/reader.c\
    qiniu/resumable_io.c\
    qiniu/rs.c\
    qiniu/rsf.c\
    qiniu/tm.c


all: $(SOURCE_FILES)
	gcc -g -c -fPIC $^ $(INCLUDE_PATH) -lcurl -lcrypto -lssl -lm
	ar rcs libqiniu.a *.o
	mkdir -p publish/lib/
	mkdir -p publish/include/qiniu/
	mkdir -p publish/include/cJSON/
	mkdir -p publish/include/b64/
	cp b64/b64.h b64/urlsafe_b64.h publish/include/b64/
	cp cJSON/CJSON.h publish/include/cJSON/
	cp qiniu/*.h publish/include/qiniu/
	mv libqiniu.a publish/lib/
	gcc -shared -o libqiniu.so *.o $(LINK_PATH) -lcurl -lcrypto -lssl -lm
	rm *.o
	mv libqiniu.so publish/lib/
```

4. 最终得到的构建完毕的发布包：

```
publish
├── include
│   ├── b64
│   │   ├── b64.h
│   │   └── urlsafe_b64.h
│   ├── cJSON
│   │   └── CJSON.h
│   └── qiniu
│       ├── base.h
│       ├── cdn.h
│       ├── conf.h
│       ├── emu_posix.h
│       ├── fop.h
│       ├── http.h
│       ├── io.h
│       ├── macro.h
│       ├── qetag.h
│       ├── reader.h
│       ├── resumable_io.h
│       ├── rs.h
│       ├── rsf.h
│       └── tm.h
└── lib
    ├── libqiniu.a
    └── libqiniu.so
```