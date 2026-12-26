# Auto.js Pro 9 官方文档离线镜像（2026-12-26）

> **版本/授权说明**：Auto.js Pro 9 为**付费版本**（闭源商业软件），官方未公开源码仓库；本仓库复刻的是 Auto.js Pro 9 对应的**官方文档**（`v9/` 第二代 API 文档）及配套 Auto.js Pro 文档全站离线镜像，按原站目录结构与侧边栏顺序原样保存，不依赖原作者服务器。

## 一键直达

| 内容 | 本仓库内直达链接 | 文件数 |
|---|---|---:|
| 文档首页 | [index.html](./index.html) | 1 |
| **Auto.js Pro 9 API 文档（v9）** | [v9/generated/index.html](./v9/generated/index.html) | 142 |
| Pro 使用指南 | [guide/](./guide/) | 11 |
| 第一代 API 文档（v8） | [v8/](./v8/) | 46 |
| 自定义函数 | [custom/](./custom/) | 5 |
| 示例与演示 | [demo/](./demo/) | 6 |
| 博客 | [blog/](./blog/) | 7 |
| 源码示例 | [source-code/](./source-code/) | 1 |

合计 213 个页面、718 个文件（含 `assets/` 静态资源与 `logo.png`）。

## 来源与镜像信息

- **文档来源**：<http://autojs.cc/>（Auto.js Pro 文档站，VuePress 2 + Hope 主题，社区维护）
- **镜像时间**：2026-12-22；独立仓库建立时间：2026-12-26
- **原站状态**：官方 `pro.autojs.org/docs` 当前返回 404，原 `hyb1996.github.io/AutoJs-Docs` 已 404；本仓库内副本可长期离线查阅。
- **版权说明**：文档内容版权归 Auto.js Pro 原作者及文档维护者所有，本仓库仅作离线备份与镜像保存，未修改原文。

## 本地阅读方式

在本仓库根目录执行：

```bash
python -m http.server 8000
```

然后浏览器访问 <http://localhost:8000/>。VuePress 站点资源使用根路径，必须通过 HTTP 服务访问，直接双击 `index.html` 无法正常加载样式和脚本。

## 与其他 Auto.js 文档的区别

Auto.js（4.x）、Auto.js Pro、AutoJs6 是三套不同的文档，内容互不相同：

- **Auto.js Pro 9 文档**：本仓库（`v9/` + `guide/`）
- **AutoJs6 文档**：[ordossange/AutoJs6](https://github.com/ordossange/AutoJs6)（上游源码完整镜像，MPL-2.0，免费开源）
- **Auto.js 4 文档与全部 7 套文档汇总**：[ordossange/AutoJS-Open-Source-Projects-Collection](https://github.com/ordossange/AutoJS-Open-Source-Projects-Collection) 的 `autojs/docs/` 目录

---

> 如果觉得本项目（本仓库）对你有帮助，欢迎给本仓库点个 Star 支持一下，感谢！
