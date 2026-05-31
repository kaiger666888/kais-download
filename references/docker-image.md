## Docker 镜像下载

适用于拉取 Docker Hub 等仓库的大镜像。

### 推荐方案

#### 方案 1：配置 Docker 镜像加速器

```bash
# /etc/docker/daemon.json
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ]
}

sudo systemctl restart docker
```

#### 方案 2：代理拉取

```bash
# 为 Docker daemon 配置代理
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/proxy.conf << 'EOF'
[Service]
Environment="HTTP_PROXY=http://127.0.0.1:7890"
Environment="HTTPS_PROXY=http://127.0.0.1:7890"
Environment="NO_PROXY=localhost,127.0.0.1"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```

#### 方案 3：crane 导出镜像（离线场景）

```bash
# 安装 crane
go install github.com/google/go-containerregistry/cmd/crane@latest

# 通过代理拉取并导出
HTTPS_PROXY=http://127.0.0.1:7890 crane pull \
  --platform linux/amd64 \
  docker.io/library/pytorch/pytorch:2.1.0-cuda12.1-cudnn8-devel \
  pytorch.tar
```

### 关键要点

1. **Docker Hub 在国内被限流/屏蔽**，必须用镜像加速器或代理
2. **镜像加速器地址经常失效**，保持多个备用
3. **GPU 镜像（CUDA）体积大（>10GB）**，断点续传很重要，优先用 crane + 代理
4. **nvidia-container-toolkit 容器**走代理拉取可能需额外配置 `HTTPS_PROXY`
