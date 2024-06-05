本指南使用 Visual Studio 2019 Community 的版本。操作系统 Windows 10 64位。

1. 下载代码到本地

```bash
git clone https://github.com/qiniu/c-sdk.git
```

2. 该项目依赖库 `curl` 和 `openssl` 库，当然也需要保证构建工具已经被安装

```bash
vcpkg.exe install openssl
vcpkg.exe install curl
winget install -e --id Kitware.CMake
```

3. 执行 CMAKE 构建脚本

```bash
cmake -DCURL_INCLUDE_DIR=<VCPKG PATH>\installed\<VCPKG TRIPLET>\include\ -DCURL_LIBRARY=<VCPKG PATH>\installed\<VCPKG TRIPLET>\lib\libcurl.lib -DOPENSSL_ROOT_DIR=<VCPKG PATH>\installed\<VCPKG TRIPLET>\ -D CMAKE_BUILD_TYPE=Release -S . -B build
```

该命令将在 build 目录下自动创建 qiniu.sln 文件，使用 Visual Studio 打开该文件然后构建即可。或者也可以直接使用以下命令构建所有库文件和可执行文件

```bash
cmake --build build --config Release
```

4. 最终得到的构建完毕的发布包：

```
build/
└── Release/
    ├── qiniu.dll
    └── qiniu_static.lib
```