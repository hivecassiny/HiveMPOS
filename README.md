<p align="center">
  <img src="img/logo.svg" alt="HiveMPOS logo" width="1000">
</p>

<h1 align="center">HiveMPOS</h1>

<p align="center">面向挖矿代理的服务器集群管理平台</p>

<p align="center">
  <a href="https://github.com/hivecassiny/HiveMPOS/releases"><img src="https://img.shields.io/github/v/release/hivecassiny/HiveMPOS?label=release" alt="Latest release"></a>
  <a href="https://github.com/hivecassiny/HiveMPOS"><img src="https://img.shields.io/github/stars/hivecassiny/HiveMPOS?label=stars" alt="GitHub stars"></a>
  <a href="https://t.me/hivempos"><img src="https://img.shields.io/badge/Telegram-2CA5E0?logo=telegram&logoColor=white" alt="Telegram"></a>
</p>

<p align="center">
  <img src="img/hivempos_ins.gif" alt="HiveMPOS 使用演示" width="800">
</p>

## 关于 HiveMPOS

HiveMPOS 用于集中管理挖矿代理服务器。通过浏览器可以管理服务器分组、飞行表、钱包和矿池，并查看服务器与矿机运行状态。

HiveMPOS 管理服务与负责代理的**内核**是两个独立程序。你可以通过管理界面远程安装内核，也可以手动安装并接入已有内核。

- **集中管理**：通过分组管理多台代理服务器和内核。
- **飞行表**：管理转发端口、目标矿池及相关配置。
- **运行监控**：查看服务器、矿机、算力和流量等信息。
- **远程管理**：通过网页查看内核日志并管理服务器配置。
- **客户端加密**：提供本地客户端加密软件，支持数据压缩以减少流量消耗。

## 费用说明

仅使用代理功能时，软件免费。使用算力手续费功能时，软件收取用户算力的 **0.18%** 作为费用。

## 快速开始

### Linux 安装

适用于 **Linux amd64**。安装脚本需要 root 权限，并使用 systemd 管理服务。请先确保服务器能够访问 GitHub，再执行：

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/hivecassiny/HiveMPOS/main/install.sh)
```

根据脚本提示选择语言和安装选项。脚本也提供服务启动、停止、重启、状态查看、日志查看和更新等管理操作。

### Windows 安装

1. 下载 [Windows amd64 安装包](https://github.com/hivecassiny/HiveMPOS/releases/latest/download/hivempos_windows_amd64.zip)。
2. 解压后运行 `hivempos_windows_amd64.exe`。

其他可用版本请查看 [Releases](https://github.com/hivecassiny/HiveMPOS/releases)。

### 首次访问

1. 在浏览器中打开 `http://服务器IP:10000`；如果在本机运行，可以访问 `http://127.0.0.1:10000`。
2. 按页面提示完成首次设置和管理员账号创建。
3. 登录后添加服务器，安装或接入内核，再配置钱包、矿池和飞行表。

如果无法访问，请检查服务状态，以及服务器防火墙和云服务商安全组是否允许访问管理端口。管理页面应限制为可信网络访问。

## 文档与支持

- [使用教程](docs/tutorial/cn/index.html)
- [中文 API 文档](docs/api/cn/index.html)
- [English API documentation](docs/api/en/index.html)
- [版本下载](https://github.com/hivecassiny/HiveMPOS/releases)
- [Telegram 社区](https://t.me/hivempos)
- [提交问题](https://github.com/hivecassiny/HiveMPOS/issues)

## 服务条款

    1.本客户端设计、维护人员仅提供技术服务，不以营利为目的，本客户端的运行遵守服务器所在地的法律法规。本客户端用户必须严
      格按照当地法律法规使用本软件，如使用本客户端违反当地法律，应承担相应的法律责任。
    2.在使用本应用程序之前，请详细阅读本应用程序的描述。如果用户没有因本应用程序的技术问题造成任何损失，由用户自行负责，
      损失由应用程序开发和维护人员负责。无论如何，用户不得就此向开发者或维护者提出索赔或诉讼。
    3.您应确保您不是中国大陆、古巴、伊朗、朝鲜、叙利亚、俄罗斯或其他受相关国家或政府或国际机构管理或执行的制裁的国家或地
      区的居民。由此产生的法律责任由本人承担。

## 许可证

详见 [LICENSE](LICENSE)。
