## GitHub Release 大文件下载

适用于下载 GitHub Release 中的大文件资产（模型权重、数据集压缩包等）。

### 推荐方案

#### 方案 1：ghproxy 加速（首选）

```bash
# 原始 URL
ORIGINAL_URL="https://github.com/user/repo/releases/download/v1.0/large-file.bin"

# 通过 ghproxy 加速
aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none --continue=true \
  "https://ghproxy.net/${ORIGINAL_URL}"
```

#### 方案 2：直连 + 代理

```bash
aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none --continue=true \
  --all-proxy=http://127.0.0.1:7890 \
  "https://github.com/user/repo/releases/download/v1.0/large-file.bin"
```

#### 方案 3：gh CLI

```bash
gh release download v1.0 --repo user/repo \
  --pattern "*.bin" \
  --dir /data/downloads \
  --clobber
```

### 常用 ghproxy 镜像

| 镜像 | 状态（2026-05） |
|------|----------------|
| ghproxy.net | 可用 |
| mirror.ghproxy.com | 视情况 |

> ghproxy 镜像经常变动，如不可用则切换到代理直连方案。

### 关键要点

1. **GitHub Release 大文件 (>50MB) 优先用 ghproxy**，国内直连慢且不稳定
2. **ghproxy 失效时切代理直连**，aria2c + Clash
3. **gh CLI 适合已认证的小文件下载**，大文件还是 aria2c
