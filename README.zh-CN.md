# som-models

[English](README.md) | 简体中文

本仓库用于整理 InHand 核心板（SoM）的 AI 模型来源、兼容性说明和可复现的基准测试。

## 状态

本仓库尚未提供模型清单、模型下载、编译脚本或基准测试结果，也未公布在 Core62L 上验证过的模型与运行时组合。

## 相关仓库

- [Core62L](https://github.com/inhandnet/Core62L) 提供板级支持包和系统镜像构建说明。
- [som-docs](https://github.com/inhandnet/som-docs) 收录 [Core62L 应用开发指南](https://github.com/inhandnet/som-docs/tree/master/docs/core62l/application-development)。
- [som-tools](https://github.com/inhandnet/som-tools) 用于维护可复用的开发工具。
- [som-examples](https://github.com/inhandnet/som-examples) 用于维护可运行的应用演示和示例项目。

## 参与贡献

请向 `master` 提交拉取请求（PR）。贡献模型资料或基准测试时，请提供其他开发者复现结果所需的信息。

- 注明模型来源网址、版本、许可证和 SHA-256 校验值。请链接到原始权重，分享文件前先确认再分发权限。
- 列出核心板型号、系统镜像、运行时和用到的转换或编译工具，并注明各自版本。
- 说明输入数据、预处理步骤、运行命令和预期输出。如报告推理时延，请附上预热次数、计时次数、单位和原始结果。

请区分已经上板实测的组合和未经验证的组合。

## 安全

分享日志前请移除凭据和私有数据。发现安全漏洞时，请私下联系维护者。

## 许可证

本仓库采用 [Apache License 2.0](LICENSE)。第三方模型、权重和数据集各自适用原有许可。
