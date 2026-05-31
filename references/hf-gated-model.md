## HuggingFace Gated 模型下载

适用于需要认证才能访问的模型，如 Google Gemma、Meta LLaMA 等。

### 环境

- 国内网络，本地 HTTP 代理 `127.0.0.1:7890`（Clash）
- HF token 已配置（`~/.cache/huggingface/token`）
- 已安装 aria2c

### 踩坑记录

| 尝试 | 方式 | 结果 | 原因 |
|------|------|------|------|
| 1 | aria2c + hf-mirror.com | 403 | gated 模型镜像不支持/未同步 |
| 2 | aria2c 直连 huggingface.co | 超时 | 无代理，网络不通 |
| 3 | hf download CLI + 代理 | SSL 错误，返回本地缓存 | Python urllib 通过 HTTP 代理访问 HTTPS 有 SSL 兼容问题 |
| 4 | aria2c + 代理 + token，多 -o 参数 | 只有 shard 5 成功 | aria2c 多 -o 配多 URL 行为不符合预期 |
| 5 | aria2c + 代理 + token + input file | ✅ 全部成功 | 正确方式 |

### 最终可用方案

```bash
# 1. 读取 HF token
HF_TOKEN=$(cat ~/.cache/huggingface/token)

# 2. 写 input file（每条 URL 配 dir 和 out）
cat > /tmp/dl.txt << 'EOF'
https://huggingface.co/google/gemma-7b/resolve/main/model-00001-of-00004.safetensors
  dir=/data/models/gemma-7b
  out=model-00001-of-00004.safetensors

https://huggingface.co/google/gemma-7b/resolve/main/model-00002-of-00004.safetensors
  dir=/data/models/gemma-7b
  out=model-00002-of-00004.safetensors

# ... 继续列出所有文件
EOF

# 3. aria2c 下载
aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none --continue=true \
  --all-proxy=http://127.0.0.1:7890 \
  --header="Authorization: Bearer ${HF_TOKEN}" \
  -i /tmp/dl.txt
```

### 获取文件列表

```bash
# 通过 HF API 获取模型文件列表
curl -s -H "Authorization: Bearer ${HF_TOKEN}" \
  https://huggingface.co/api/models/google/gemma-7b \
  | jq -r '.siblings[].rfilename'

# 或用 huggingface-cli（如果能正常连接）
huggingface-cli download google/gemma-7b --dry-run
```

### 关键要点

1. **Gated 模型不能走 hf-mirror**，必须直连 huggingface.co 并带 Bearer token
2. **直连需代理**，aria2c 用 `--all-proxy` 传 HTTP 代理即可
3. **Python hf CLI 通过 HTTP 代理访问 HTTPS 有 SSL 问题**，不如 aria2c 稳定
4. **aria2c 多文件下载必须用 `-i` input file 格式**，不能多个 `-o` 配多个 URL
5. **断点续传**：中断后重新执行相同命令即可恢复（`--continue=true`）

### 批量生成 input file 脚本

```bash
#!/bin/bash
# 用法: ./gen-dl.sh <repo> <output-dir>
# 示例: ./gen-dl.sh google/gemma-7b /data/models/gemma-7b

REPO=$1
OUT_DIR=$2
HF_TOKEN=$(cat ~/.cache/huggingface/token)

curl -s -H "Authorization: Bearer ${HF_TOKEN}" \
  "https://huggingface.co/api/models/${REPO}" \
  | jq -r --arg base "https://huggingface.co/${REPO}/resolve/main" \
    --arg dir "${OUT_DIR}" \
    '.siblings[].rfilename | "\($base)/\(.)\n  dir=\($dir)\n  out=\(.)\n"'

# 重定向到文件:
# ./gen-dl.sh google/gemma-7b /data/models/gemma-7b > /tmp/dl.txt
```
