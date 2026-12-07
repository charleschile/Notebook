# AI Infra 学习笔记

我用三门课学习大模型系统，沿着一个请求从网关走到推理引擎，再回到训练阶段看模型的计算和显存开销。

| 方向 | 课程和材料 | 第一个实验 |
| --- | --- | --- |
| 大模型网关 | [LiteLLM Academy](https://www.litellm.ai/course) · [网关课程导读](https://docs.litellm.ai/blog/litellm-gateway-course) | 从 *Follow one request* 看鉴权和路由，再启动本地网关，用健康检查确认数据库已连接。 |
| 推理加速 | [《从零手搓 SGLang》中文课程](https://datawhalechina.github.io/zero-to-sglang/ch/) · [课程代码](https://github.com/datawhalechina/zero-to-sglang) | 按 Part 0 部署 Qwen3-0.6B，发出一次生成请求。熟悉服务后，在相同输入、输出长度下比较不同并发的首 token 延迟和吞吐。 |
| 训练加速 | [Stanford CS336 课程主页](https://cs336.stanford.edu/) · [A2 Systems 作业](https://github.com/stanford-cs336/assignment2-systems) | 结合第 2、5–8 讲，用 A2 提供的模型实现测量一次训练步的耗时和峰值显存，再找最耗时的算子。 |

## 安装与实验记录

- [环境安装与验收](setup.md)汇总共用工具、各课程独立环境和验证命令。
- [学习日志](log.md)按日期记录实际执行的步骤、关键输出和待解决的问题。
