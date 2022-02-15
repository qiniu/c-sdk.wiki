1. 下载代码到本地

```bash
git clone https://github.com/qiniu/c-sdk.git
```

2. 该项目依赖库 curl 和 openssl 库，当然也需要保证构建工具已经被安装

```bash
brew install curl openssl cmake
```

3. 执行 CMAKE 构建脚本（CMAKE 版本 >= 3.13.0）

```bash
cmake -DOPENSSL_ROOT_DIR="$(brew --prefix)/opt/openssl/" -DCMAKE_BUILD_TYPE=RELEASE -S . -B build
cmake --build build
# 准备发布包
mkdir -p publish/lib/
mkdir -p publish/include/qiniu/
mkdir -p publish/include/cJSON/
mkdir -p publish/include/b64/
cp b64/b64.h b64/urlsafe_b64.h publish/include/b64/
cp cJSON/CJSON.h publish/include/cJSON/
cp qiniu/*.h publish/include/qiniu/
cp build/libqiniu_static.a publish/lib/
cp build/libqiniu.dylib publish/lib/
```

4. 最终得到的构建完毕的发布包：

```
publish
├── include
│  ├── b64
│  │  ├── b64.h
│  │  └── urlsafe_b64.h
│  ├── cJSON
│  │  └── CJSON.h
│  └── qiniu
│     ├── base.h
│     ├── cdn.h
│     ├── conf.h
│     ├── emu_posix.h
│     ├── fop.h
│     ├── http.h
│     ├── io.h
│     ├── macro.h
│     ├── multipart_upload.h
│     ├── qetag.h
│     ├── reader.h
│     ├── recorder.h
│     ├── recorder_key.h
│     ├── recorder_utils.h
│     ├── resumable_io.h
│     ├── rs.h
│     ├── rsf.h
│     └── tm.h
└── lib
   ├── libqiniu.dylib
   └── libqiniu_static.a
```