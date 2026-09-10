# So Novel 使用文档

**So Novel** 是一款通用的网页内容提取与电子书导出工具，以「书源规则」驱动的抓取引擎，
从网页中提取结构化内容并导出为 **EPUB / TXT / HTML / PDF** 等格式。

提供 **Web 界面（支持移动端）/ 终端交互 / 命令行** 三种使用方式。

---

## 目录

| 页面 | 内容 |
|---|---|
| [功能特性](功能特性) | 检索、抓取、内容处理、导出、部署能力总览 |
| [安装与部署](安装与部署) | Docker Compose / Docker Run / 运行包 / 源码构建 |
| [配置说明](配置说明) | 全部配置项含义，以及在 Web 界面修改配置的方法 |
| [书源说明](书源说明) | 内置书源集、规则格式、自定义与 legado 转换 |
| [常见问题](常见问题) | 搜索无结果、下载失败、格式兼容等排查 |
| [使用声明与开源协议](使用声明与开源协议) | 使用范围与 AGPL-3.0 协议说明 |

---

## 快速开始（Docker）

```bash
git clone https://github.com/hanyuestar/so-novel.git
cd so-novel
docker compose up -d
```

访问 <http://localhost:7765> 即可使用。

| 宿主目录 | 容器路径 | 用途 |
|---|---|---|
| `./downloads` | `/sonovel/downloads` | 下载的电子书（持久化） |
| `./config` | `/sonovel/config` | 配置文件（持久化） |
| `./rules` | `/sonovel/rules` | 书源规则（持久化） |

---

## ⚠️ 使用声明

> **本项目仅用于个人学习、技术研究与交流，禁止任何形式的商业化盈利行为。**

本项目采用 [AGPL-3.0](https://github.com/hanyuestar/so-novel/blob/main/LICENSE) 开源协议，
请在遵守协议与当地法律法规的前提下使用。详见
[使用声明与开源协议](使用声明与开源协议)。

## 免责声明

本工具仅提供网页内容提取与格式转换的技术能力，不提供、不存储、不传播任何内容。
通过本工具获取的内容版权归原作者及权利人所有，请勿用于商业用途或非法传播。
因使用本工具产生的一切后果由使用者自行承担。

## 致谢

本项目基于开源项目 [so-novel](https://github.com/freeok/so-novel) 二次开发，
感谢原作者 [@pcdd](https://github.com/freeok) 与社区贡献者。
