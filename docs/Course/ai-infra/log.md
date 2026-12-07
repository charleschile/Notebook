# AI Infra 学习日志

## 2026-12-07 · 在 WSL2 中识别 RTX 5080

今天完成了三门课的第一项环境检查：Ubuntu 24.04 可以反复进入，Linux 终端里的 `nvidia-smi` 可以读到 RTX 5080。

### 实际操作

1. 从 PowerShell 执行 `wsl -d Ubuntu-24.04` 进入 Ubuntu。终端起始位置为 `/mnt/c/WINDOWS/system32`，对应启动 PowerShell 时的 Windows 工作目录。
2. 在 Ubuntu 执行 `cd ~` 回到 Linux 用户主目录，提示符显示 `~`。执行 `ls` 时没有列出可见条目。用 `exit` 退出，再从 PowerShell 进入成功。
3. 在 PowerShell 执行 `wsl --update`，系统反馈 WSL 已是最新版本；`wsl --list --verbose` 显示默认发行版 `Ubuntu-24.04`，状态为 `Running`，版本为 `2`。
4. 在 Ubuntu 中执行 `nvidia-smi`，读取显卡型号、显存和驱动信息。

### GPU 检查结果

| 项目 | 终端实测 |
| --- | --- |
| 采样时间 | 2026-12-07 23:10:24（本机时间） |
| GPU | NVIDIA GeForce RTX 5080 |
| 显存 | 16303 MiB 总量，采样时使用 1922 MiB |
| NVIDIA-SMI | 620.67.01 |
| KMD / CUDA UMD | 621.01 / 13.5 |

这次验证到了 **WSL2 可以识别 GPU**。`CUDA UMD 13.5` 是驱动报告的 CUDA 支持版本；WSL 中的 CUDA Toolkit、PyTorch 和推理服务需要分别验证。当前还没有课程实验的延迟或吞吐数据。

### 下一次从这里开始

- [ ] 按[共用环境步骤](setup.md)安装并验证 Ubuntu 里的 Git、uv 和 Python 3.12，建立 `~/ai-courses`。
- [ ] 启动 LiteLLM 本地网关，记录 readiness 返回的网关和数据库状态。
- [ ] 启动 SGLang 的 Qwen3-0.6B，保存第一条实际生成结果。
- [ ] 在 CS336 A2 环境执行 CUDA 张量测试，再做一次单卡训练性能测量。
