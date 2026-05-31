## 网盘大文件下载

适用于百度网盘、阿里云盘等国内网盘的大文件批量下载。

### 阿里云盘

#### 方案 1：alist + aria2c（推荐）

```bash
# 1. 安装 alist
curl -fsSL "https://alist.nn.ci/v3.sh" | bash -s install

# 2. 启动并配置阿里云盘账号
alist server
# 访问 http://localhost:5244 配置

# 3. 通过 aria2c 下载
aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none --continue=true \
  "http://localhost:5244/d/阿里云盘/路径/文件名"
```

### 百度网盘

#### 方案 1：BaiduPCS-Go（开源工具）

```bash
# 下载登录
BaiduPCS-Go login

# 下载文件
BaiduPCS-Go d /path/to/file /local/dir
```

#### 方案 2：浏览器 + IDM/aria2 插件

直接在浏览器中获取下载链接，交给 aria2c 多线程下载。

### 关键要点

1. **阿里云盘用 alist 最稳定**，支持 WebDAV 协议
2. **百度网盘限速严重**，官方客户端体验差，推荐第三方工具
3. **大文件 (>4GB) 注意文件系统格式**，FAT32 不支持单文件 >4GB
