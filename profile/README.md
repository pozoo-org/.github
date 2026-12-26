# Pozoo · 破竹

面向全球外贸双向场景的 AI 贸易基础设施：既为**中国外贸企业**提供海外精准买家发现、官网 AI 核验、决策人调研、社媒达人寻源与全球海关情报，也为**海外 B2B 买家**提供免费的 AI-to-Factory 逆向寻源网络。

- 官网：`https://pozhuai.com`
- 工作台：`https://app.pozhuai.com`
- 海外寻源：`https://sourcing.pozhuai.com`
- 统一 MCP 与开放 API：`https://api.pozhuai.com` · `npx -y pozoo setup`（[npm `pozoo`](https://www.npmjs.com/package/pozoo) · 官方 MCP Registry `io.github.pozoo-org/pozoo`）

## 核心仓库分工

### 主力迭代仓（Core · 4 仓）

| 仓库 | 可见性 | 职责定位 |
| --- | --- | --- |
| **`pozoo-server`** | 私有 | 唯一后端 API、异步获客引擎、唯一 PostgreSQL、账号积分体系与统一 MCP / OAuth 2.1 网关 |
| **`pozoo-plugins`** | 公开 | 唯一对外 AI 生态分发仓（npm 安装器 `pozoo`、统一 Skill 与官方 MCP Registry 清单） |
| **`pozoo-site`** | 私有 | 多场景公开官网矩阵（主站 `pozhuai.com` + 海外寻源 `sourcing.pozhuai.com` + 未来垂直子站） |
| **`pozoo-app`** | 私有 | 登录后统一 SaaS 业务工作台（`app.pozhuai.com`）及内嵌 Chrome / Edge 伴侣扩展 |

### 配套与暂缓仓（2 仓）

| 仓库 | 可见性 | 职责定位 |
| --- | --- | --- |
| **`pozoo-admin`** | 私有 | 内部运营管理后台与海外寻源承接台（`admin.pozhuai.com`，低频维护） |
| **`pozoo-sourcing-desktop`** | 公开 | 海外买家 AI 桌面客户端（已发 `v1.0.0` 双端安装包，后续演进暂缓） |

> 其余早期原型与 Cloudflare 过渡仓库（`prospecting-*`、`pozoo-desktop-releases`、`pozoo-sourcing-admin`、`pozoo-sourcing`）均已归档封存。
