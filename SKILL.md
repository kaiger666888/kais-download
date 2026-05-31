---
name: kais-download
description: "各类大文件下载经验总结与参考库（国内网络环境）。覆盖 HuggingFace 模型/数据集、GitHub Release、网盘大文件、Docker 镜像等场景。触发词：下载经验, 下载失败, 下载技巧, aria2c, 代理下载, 断点续传, 大文件下载, 模型下载, 数据集下载, hf下载, hf-mirror, gated模型, gemma下载, llama下载, huggingface download"
---

# kais-download

通用下载经验库——国内网络环境下各类大文件下载的踩坑记录和可用方案。

## 环境假设

- 国内网络，本地 HTTP 代理 `127.0.0.1:7890`（Clash）
- 已安装 aria2c、curl、wget
- HF token 已配置（`~/.cache/huggingface/token`，gated 模型需认证）

## 核心原则

1. **gated 模型不走镜像**：hf-mirror 不支持/未同步 gated 模型，必须直连 huggingface.co
2. **直连必带代理**：aria2c 用 `--all-proxy=http://127.0.0.1:7890`
3. **多文件用 input file**：aria2c 多文件下载必须用 `-i` 格式，不能多个 `-o` 配多个 URL
4. **优先 aria2c**：Python 工具（hf CLI）通过 HTTP 代理访问 HTTPS 有 SSL 兼容问题，aria2c 更稳
5. **断点续传**：aria2c 加 `--continue=true`，意外中断可恢复

## 经验库索引

按场景分类，详细踩坑记录见 references/：

| 场景 | 文件 | 关键词 |
|------|------|--------|
| HuggingFace gated 模型 | `references/hf-gated-model.md` | Gemma, LLaMA, Bearer token, aria2c input file |
| HuggingFace 开放模型 | `references/hf-open-model.md` | hf-mirror, aria2c, wget |
| GitHub Release | `references/github-release.md` | ghproxy, aria2c, release asset |
| Docker 镜像 | `references/docker-image.md` | registry mirror, crane, docker pull |
| 网盘大文件 | `references/cloud-drive.md` | 百度网盘, 阿里云盘, aria2c |

## 使用流程

<!-- FREEDOM:high -->

### 当用户遇到下载问题时

1. **识别场景**：判断下载目标类型（HF 模型 / GitHub / Docker / 网盘 / 其他）
2. **匹配经验**：查找 references/ 中对应场景的经验文档
3. **给出方案**：优先推荐已验证可用的方案，列出踩坑记录供参考
4. **记录新经验**：如果遇到新的踩坑场景，创建新的 references/ 文件并更新索引

### 当用户分享新的下载经验时

1. **结构化记录**：按统一格式整理（环境 / 踩坑 / 最终方案 / 关键要点）
2. **更新索引**：在 SKILL.md 经验库索引中添加条目
3. **分类归档**：创建或追加到 references/ 对应文件

<!-- /FREEDOM:high -->

## 新经验记录模板

记录新踩坑经验时使用以下格式：

```markdown
## [场景名称]

### 环境
- 网络条件
- 已有工具/配置

### 踩坑记录
| 尝试 | 方式 | 结果 | 原因 |
|------|------|------|------|
| 1 | ... | ... | ... |
| N | ... | ✅ 成功 | ... |

### 最终可用方案
\`\`\`bash
# 具体命令
\`\`\`

### 关键要点
1. ...
```

## 通用工具速查

### aria2c 常用参数

```bash
aria2c -x 16 -s 16 -k 1M \
  --file-allocation=none \
  --continue=true \
  --all-proxy=http://127.0.0.1:7890 \
  --header="Authorization: Bearer ${HF_TOKEN}" \
  -i /tmp/input.txt
```

- `-x 16`：单服务器最大连接数
- `-s 16`：分片数
- `-k 1M`：最小分片大小
- `--file-allocation=none`：不预分配磁盘空间（SSD 友好）
- `--continue=true`：断点续传

### wget 常用参数

```bash
wget -c --proxy=on -e "http_proxy=127.0.0.1:7890" URL
```

### curl 常用参数

```bash
curl -L -C - --proxy http://127.0.0.1:7890 -o OUTPUT URL
```
