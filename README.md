# MEF

[![Ascend](https://img.shields.io/badge/Community-Ascend-blue.svg)](https://www.hiascend.com/) [![MindEdge](https://img.shields.io/badge/Community-MindEdge-blue.svg)](https://www.hiascend.com/cn/developer/software/mindedge) [![License](https://badgen.net/badge/License/MulanPSL-2.0/blue)](https://gitcode.com/Ascend/MEF/blob/master/LICENSE.md)

## ✨ 最新消息

🔹 **[2026.04.25]**：🚀 [MEF 26.0.0 Release 版本发布](https://gitcode.com/Ascend/MEF/releases/v26.0.0)<br>
🔹 **[2025.12.30]**：🚀 MEF 开源发布

## ℹ️ 简介

MEF 是一款定位为被集成的轻量化端边云协同使能框架，用于智能边缘设备使能，提供边缘节点管理、边缘推理应用生命周期管理等边云协同能力。可通过 MEF Edge 和 MEF Center 进行边云协同管理，用户可通过二次开发，对接 ISV（Independent Software Vendor）业务平台，集成所需功能。

- **MEF Edge**：部署在智能边缘设备上，负责与中心网管对接，完成智能推理业务（容器应用）的部署和管理，为算法应用提供服务。
- **MEF Center**：部署在通用服务器上，负责对边缘节点实现批量管理、业务部署和系统监测。

## 📂 目录结构

关键目录如下，详细目录介绍参见[项目目录](./docs/zh/dir_structure.md)。

    MEF                             # 项目根目录
    ├── build                       # 构建相关目录
    ├── docs                        # 文档目录
    │   └── zh                      # 中文文档目录
    └── src                         # 源码目录
        ├── common-utils            # 公共工具库
        ├── device-plugin           # 设备插件组件
        ├── mef-center              # MEFCenter 中心组件代码
        └── mef-edge                # MEFEdge 边缘组件代码

## 🔌 兼容性信息

MEF 支持的产品形态和 OS 清单如下：

| 安装节点 | 软件 | 产品形态 | 软件架构 | 操作系统 |
|:-------|:----|:--------|:--------|:--------|
| 管理节点 | MEF Center | 通用服务器 | AArch64 / x86_64 | Ubuntu 20.04 / OpenEuler 22.03 |
| 计算节点 | MEF Edge | Atlas 200I A2 加速模块 / Atlas 200I DK A2 开发者套件 | AArch64 | OpenEuler 22.03 / Ubuntu 22.04 |
| 计算节点 | MEF Edge | Atlas 500 Pro 智能边缘服务器（插 Atlas 300I Pro 推理卡） | AArch64 | OpenEuler 22.03 |

## ⚙️ 功能介绍

| 功能类型 | 描述 |
|:--------|:-----|
| [节点管理](docs/zh/user_guide/RESTful.md#节点管理接口) | 支持对节点组和节点进行创建、查询、修改、删除、纳管等操作 |
| [容器应用管理](docs/zh/user_guide/RESTful.md#容器应用管理接口) | 支持容器应用的创建、查询、更新、删除，以及部署到节点组、从节点组卸载等操作 |
| [日志收集](docs/zh/user_guide/RESTful.md#日志收集接口) | 支持收集并导出 MEF Edge 日志，实现日志排查和设备状态监测 |
| [配置管理](docs/zh/user_guide/RESTful.md#配置接口) | 支持根证书导入/查询/删除、吊销列表导入、镜像下载信息配置等 |
| [告警管理](docs/zh/user_guide/RESTful.md#告警事件信息接口) | 支持查询告警或事件信息 |
| [软件升级](docs/zh/user_guide/RESTful.md#升级接口) | 支持通过 MEF Center 进行 MEF Edge 的在线升级、同版本升级和版本回退 |
| [北向接口](docs/zh/user_guide/RESTful.md#接口参考) | 提供 APIG 服务，实现外部访问接入、北向接口限流及转发 |

## � 快速入门

云边协同的应用流程主要包括安装 MEF、二次开发集成和管理边缘节点及容器应用三部分，具体内容请参考[使用指导](docs/zh/user_guide/usage.md)。

![MEF应用流程图](./docs/zh/figures/MEF-Edge和MEF-Center云边协同应用流程.png)

## 📦 安装指南

MEF 支持通过正式版本软件包安装或自行编译构建两种方式。

- 正式版本软件包获取：[Releases](https://gitcode.com/Ascend/MEF/releases)
- 自行编译构建请参考[编译流程](docs/zh/user_guide/installation_guide.md)

安装前请了解安装须知和环境准备要求，具体请参见[安装 MEF](docs/zh/user_guide/installation_guide.md)。

- [安装部署 MEF Center](docs/zh/user_guide/installation_guide.md#安装部署mef-center)
- [安装部署 MEF Edge](docs/zh/user_guide/installation_guide.md#安装部署mef-edge)

## � 使用指南

- [接口参考（RESTful API）](docs/zh/user_guide/RESTful.md)
- [FAQ](docs/zh/user_guide/faq.md)
- [安全加固建议](docs/zh/user_guide/security_hardening.md)
- [通信矩阵](https://www.hiascend.com/document/detail/zh/mindedge/730/commumatrix/Communication_matrix_0001.html)
- [附录（公网地址 / 环境变量 / 用户信息）](docs/zh/user_guide/appendix.md)

## 🔀 版本维护策略

| 版本 | 维护策略 | 当前状态 | 发布日期 | 后续状态 | EOL 日期 |
|:----|:--------|:--------|:--------|:--------|:--------|
| master | 长期支持 | 开发 | 在研分支，不发布 | - | - |

版本配套详情请参考[版本配套说明](docs/zh/release_notes_MEF.md#版本配套说明)。

## 🛠️ 贡献指南

欢迎参与项目贡献。贡献流程如下：

1. Fork 本仓库并 Clone 到本地
2. 创建开发分支
3. 本地自测并通过所有单元测试
4. 提交代码并新建 Pull Request
5. 根据评审意见修改代码并重新提交

## ⚖️ 相关说明

🔹 [版本说明](docs/zh/release_notes_MEF.md)
🔹 [安全加固](docs/zh/user_guide/security_hardening.md)
🔹 [许可证声明](LICENSE.md)
🔹 [文档许可证声明](./docs/LICENSE.md)
🔹 [免责声明](docs/zh/user_guide/appendix.md)

## License

MEF 以 Mulan PSL v2 许可证许可，对应许可证文本可查阅 [LICENSE](LICENSE.md)。
MEF docs 目录下的文档适用 CC-BY 4.0 许可证，具体请参见 [LICENSE](./docs/LICENSE.md) 文件。

## 🤝 建议与交流

| 资源 | 说明 |
|:----|:-----|
| [FAQ](docs/zh/user_guide/faq.md) | 常见问题解答与使用答疑 |
| [创建 Issue](https://gitcode.com/Ascend/MEF/issues/create/choose) | 提交 Bug、需求或建议 |
| [社区任务](https://gitcode.com/Ascend/MEF/issues) | 查看和认领社区任务 |
