## HuggingFace 开放模型下载

适用于无需认证的公开模型，可用镜像加速。

### 推荐方案

#### 方案 1：hf-mirror + aria2c（首选）

```bash
cat > /tmp/dl.txt << 'EOF'
https://hf-mirror.com/Qwen/Qwen2.5-7B-Instruct/resolve/main/model-00001-of-00004.safetensors
  dir=/data/models/Qwen2.5-7B-Instruct
  out=model-00001-of-00004.safetensors
# ... 其他文件
EOF

aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none --continue=true \
  -i /tmp/dl.txt
```

#### 方案 2：hf-mirror + wget（简单下载）

```bash
wget -c https://hf-mirror.com/Qwen/Qwen2.5-7B-Instruct/resolve/main/config.json \
  -O /data/models/Qwen2.5-7B-Instruct/config.json
```

#### 方案 3：huggingface-cli（小模型）

```bash
export HF_ENDPOINT=https://hf-mirror.com
huggingface-cli download Qwen/Qwen2.5-7B-Instruct \
  --local-dir /data/models/Qwen2.5-7B-Instruct
```

### 关键要点

1. **开放模型优先走 hf-mirror**，国内直连速度快
2. **大文件 (>1GB) 用 aria2c**，多线程加速
3. **小文件或少量文件用 wget/huggingface-cli** 即可
4. **设置 `HF_ENDPOINT=https://hf-mirror.com`** 可让所有 HF 工具自动走镜像
