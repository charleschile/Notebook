# 环境安装与验收

本机使用 Windows 11、Ubuntu 24.04（WSL2）和一张 RTX 5080 16 GB。最近一次已验证的状态见[学习日志](log.md)。以下命令是复现步骤，课程环境在执行验收命令后再记为完成。

## 共用环境

### 1. 在 PowerShell 检查 WSL2

首次配置可在管理员 PowerShell 运行 `wsl --install -d Ubuntu-24.04`，按提示重启、创建 Linux 用户。本机已完成这一项。日常可以直接进入 Ubuntu 用户主目录：

```powershell
wsl --list --verbose
wsl -d Ubuntu-24.04 --cd ~
```

在 Ubuntu 中运行 `pwd` 确认位置，再用 `nvidia-smi` 检查 GPU。WSL 使用 Windows 提供的 NVIDIA 驱动。[微软 WSL 安装指南](https://learn.microsoft.com/zh-cn/windows/wsl/install) · [NVIDIA WSL 指南](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)

### 2. 在 Ubuntu 安装工具和 Python 3.12

后续命令都在 Ubuntu 的 Bash 中执行，课程代码放在 Linux 文件系统。Windows 安装的 Python 和 Ubuntu 的课程虚拟环境分别管理。

```bash
cd ~
sudo apt update
sudo apt install -y git curl ca-certificates build-essential
curl -LsSf https://astral.sh/uv/install.sh | sh
export PATH="$HOME/.local/bin:$PATH"
uv python install 3.12
uv --version
uv python find 3.12
mkdir -p ~/ai-courses
```

验收时记录 `uv --version` 和 `uv python find 3.12` 的输出。[uv 安装文档](https://docs.astral.sh/uv/getting-started/installation/)

## LiteLLM Academy · 启动本地网关

浏览器课程可以直接开始。本地实验采用 Docker Compose。先在 Windows 安装并启动 Docker Desktop，选择 WSL 2 引擎，在 **Settings → Resources → WSL Integration** 启用 Ubuntu-24.04。[Docker Desktop 下载](https://docs.docker.com/desktop/setup/install/windows-install/) · [WSL 集成](https://docs.docker.com/desktop/features/wsl/)

```bash
docker version
docker compose version
curl -fsSL https://raw.githubusercontent.com/BerriAI/litellm/main/litellm/scripts/quickstart.sh \
  -o /tmp/litellm-quickstart.sh
LITELLM_DIR="$HOME/ai-courses/litellm" LITELLM_PORT=4000 sh /tmp/litellm-quickstart.sh
curl -fsS http://127.0.0.1:4000/health/readiness
```

验收时确认返回 `status: healthy` 和 `db: connected`。这一步验证网关及 PostgreSQL；添加上游模型后再验证对话请求。[官方 Quickstart](https://docs.litellm.ai/docs/proxy/docker_quick_start) · [健康检查](https://docs.litellm.ai/docs/proxy/health)

## SGLang · 完成第一次 GPU 推理

在独立虚拟环境安装完整 SGLang。下列命令采用课程首个实验的 CUDA 13 路线。

```bash
mkdir -p ~/ai-courses/sglang
cd ~/ai-courses/sglang
uv venv --python 3.12
uv pip install --python .venv/bin/python --prerelease=allow sglang
.venv/bin/python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.get_device_name(0))"
.venv/bin/python -m sglang.launch_server --model-path Qwen/Qwen3-0.6B --host 127.0.0.1 --port 30000
```

等待服务就绪，在第二个 Ubuntu 终端发一条真实请求：

```bash
curl -fsS http://127.0.0.1:30000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"Qwen/Qwen3-0.6B","messages":[{"role":"user","content":"用一句话解释 GPU。"}],"max_tokens":64,"chat_template_kwargs":{"enable_thinking":false}}'
```

验收时记录模型名和 `choices[0].message.content` 的实际返回。完成后在服务终端按 Ctrl+C 释放显存。Part II 的 Mini-SGLang 是另一套教学实现，届时按其仓库单独配环境。[首个服务教程](https://datawhalechina.github.io/zero-to-sglang/ch/part0/Part0-部署你的第一个SGLang服务.html) · [Mini-SGLang 代码](https://github.com/sgl-project/mini-sglang)

## Stanford CS336 · 验证 A2 单卡环境

每份作业使用自己的 `uv.lock` 和 `.venv`。A2 自带课程组的 A1 模型实现，可以直接开始训练加速实验。

```bash
cd ~/ai-courses
git clone https://github.com/stanford-cs336/assignment2-systems.git
cd assignment2-systems
uv sync --locked --python 3.12
.venv/bin/python -c "import cs336_basics, torch; print(torch.__version__, torch.version.cuda, torch.cuda.get_device_name(0)); print(torch.ones(1, device='cuda').item())"
```

验收时应看到 RTX 5080 和 `1.0`，随后再记下首个训练基准的模型配置、步耗时和峰值显存。[A2 安装说明与作业](https://github.com/stanford-cs336/assignment2-systems)
