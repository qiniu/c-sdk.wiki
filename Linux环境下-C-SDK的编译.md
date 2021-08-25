> 以 Ubuntu 为例

1. 下载代码到本地

```bash
git clone https://github.com/qiniu/c-sdk.git
```

2. 该项目依赖库 `curl` 和 `openssl` 库，当然也需要保证构建工具已经被安装

```bash
sudo apt-get install -y libcurl4-openssl-dev build-essential cmake
```

3. 执行 CMAKE 构建脚本

```bash
cmake -S . -B build
cmake --build build
```

4. 最终得到的构建完毕的发布包：

```
└── build
    ├── libqiniu_static.a
    └── libqiniu.so
```