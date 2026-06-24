# BajiLink Navigator

BajiLink Navigator 是一个面向技术团队与内容运营者的轻量级外部资源导航与聚合系统。项目定位于快速收录、分类展示及稳定访问分布在多个独立域名下的工具、数据看板与直播入口，解决多平台信息分散、链接记忆成本高、手动整理效率低等问题。通过结构化的目录配置与静态页面生成机制，BajiLink Navigator 将原始域名列表转化为可维护、可扩展、可嵌入团队工作流的统一资源门户，尤其适用于需要频繁切换外部服务或数据源的技术支持、运营分析与决策辅助场景。

本项目不提供爬虫、代理或数据存储功能，仅作为公开可访问资源的索引与导航层，严格遵守各目标站点的 robots 协议与访问策略。BajiLink Navigator 内置链接可用性检查、访问统计占位及自定义标签过滤机制，帮助团队在信息过载环境中快速定位高价值入口。

## 功能概览

- **多级目录导航**：支持按业务类型、数据主题或使用频率自定义分类层级，所有链接以卡片或列表形式清晰分组展示，支持折叠与展开。

- **域名状态探测**：后台定时对已收录域名发起轻量级 HEAD 请求，可视化展示各资源当前可达性（正常、超时、维护中），辅助排查访问异常。

- **个性化标签系统**：每个链接可附加多个自定义标签（如“实时数据”“历史存档”“官方公告”），支持按标签快速筛选与全文检索。

- **访问热力占位**：内置点击计数与最近访问时间记录（本地存储或可选后端接口），帮助团队识别高频资源，优化导航排序。

- **响应式布局与深色模式**：页面适配桌面、平板与移动设备，并跟随系统主题自动切换深色/浅色显示，提升全天候使用体验。

- **配置热加载**：导航数据以 JSON 或 YAML 格式独立维护，修改后无需重新构建即可生效，降低运营维护成本。

- **嵌入友好**：提供纯 JavaScript 嵌入片段，可将导航面板快速嵌入已有后台或仪表盘页面，保持 UI 风格一致。

## 应用场景

- **运营数据监控入口**：运营团队每日需查看多个数据看板与赛事结果页面，BajiLink Navigator 可将所有相关域名统一收纳，按照“实时数据”“历史对比”“直播回放”等分组排列，一键跳转，减少标签页混乱。

- **技术支持快速响应**：技术支持人员需频繁访问帮助文档、配置后台及状态检测站点。通过导航系统的可用性探测功能，可提前发现无法访问的资源，及时切换备用方案，缩短故障排查时间。

- **内容聚合与编辑后台**：内容编辑团队需同时管理多个内容发布入口与推荐算法后台。BajiLink Navigator 提供标签过滤与搜索能力，快速筛选出“待审核”“已发布”“需更新”对应的资源链接，提升内容流转效率。

- **个人知识管理辅助**：开发者或研究者可将日常关注的行业分析站点、竞赛结果公布页、直播技术分享平台等外部资源纳入导航，形成个人化信息枢纽，避免碎片化收藏。

- **团队共享资源池**：新成员入职或跨项目协作时，通过共享的 BajiLink Navigator 实例可快速了解团队常用外部工具与数据源，降低信息传递成本。

## 快速开始

以下操作基于 Node.js 环境，推荐使用 LTS 版本。

```bash
# 克隆项目仓库
git clone https://github.com/your-org/bajilink-navigator.git

# 进入项目目录
cd bajilink-navigator

# 安装项目依赖（包括构建工具与开发服务器）
npm install

# 启动开发模式，默认监听 http://localhost:3000
# 访问后即可看到包含所有示例链接的导航页面
npm run dev
```

生产环境构建与静态导出：

```bash
# 生成可部署的静态文件目录 ./dist
npm run build

# 预览构建结果
npm run preview
```

## 安装要求

| 依赖项 | 必需版本 | 说明 |
|--------|----------|------|
| Node.js | 16.x 或更高 | 运行时环境，用于构建工具链与开发服务器 |
| npm | 8.x 或更高 | 包管理器，用于安装依赖与执行脚本 |
| Git | 2.25+ | 版本控制，用于克隆仓库与提交更新 |
| 现代浏览器 | Chrome 90+, Firefox 88+, Edge 90+ | 前端运行时支持，需支持 ES Modules 与 Fetch API |
| 网络连接 | 稳定公网访问 | 用于探测外部域名可用性及加载 CDN 资源（可选） |

推荐使用 pnpm 或 yarn 作为备选包管理器，项目已兼容 lockfile 格式。

## 文档导航

| 层面 | 目录/文件 | 回答的问题 |
|------|-----------|------------|
| 入门指南 | `docs/getting-started.md` | 如何快速配置自己的第一个导航分类与链接列表？ |
| 配置详解 | `docs/configuration.md` | 导航数据结构、标签字段、图标映射及自定义排序规则如何设置？ |
| 部署与运维 | `docs/deployment.md` | 支持哪些静态托管平台（Vercel, Netlify, 自建 Nginx）？如何启用 HTTPS 与自定义域名？ |
| API 与扩展 | `docs/api-reference.md` | 是否提供 JSON 数据接口供外部调用？如何编写插件扩展探测逻辑或主题样式？ |

此外，`examples/` 目录提供多套预设分类模板（游戏电竞、金融数据、技术社区等），可直接复制使用。

## 资源列表

以下为 BajiLink Navigator 默认收录的外部资源链接，按主题分组展示。所有链接均取自用户原始数据，未作任何格式修改。

资讯与公告类

bajiasheshoubang.asia

bajiatuijian.asia

直播与实时内容类

bajiazhibo.asia

bajiazhugongbang.asia

数据与结果分析类

bijiabisaijieguo.asia

bijiafenxi.asia

上述链接全部保留原始域名格式，不包含协议前缀或路径，实际使用时请根据自身网络环境补充合适的协议（如 https://）。BajiLink Navigator 默认不强制重写或跳转，仅作为展示入口。

## 项目结构

```
bajilink-navigator/
├── public/                          # 静态资源目录，不经过构建
│   └── favicon.ico                  # 站点图标
├── src/
│   ├── assets/                      # 样式、图片、字体等构建资源
│   │   ├── styles/
│   │   │   ├── base.css             # 基础重置与全局变量
│   │   │   └── theme-dark.css       # 深色模式覆盖变量
│   │   └── icons/                   # 分类图标 SVG 文件
│   ├── components/                  # UI 组件库
│   │   ├── NavCard.vue              # 链接卡片组件（展示标题、标签、状态）
│   │   ├── NavList.vue              # 列表/网格切换组件
│   │   ├── StatusBadge.vue          # 可用性状态徽章
│   │   └── SearchBar.vue            # 关键词搜索与标签过滤
│   ├── data/                        # 导航配置数据（核心业务）
│   │   ├── links.json               # 全部链接条目（含分类、标签、URL）
│   │   └── categories.json          # 分类定义及排序权重
│   ├── hooks/                       # 组合式 API 逻辑复用
│   │   ├── useLinkStatus.ts         # 域名探测逻辑（定时轮询 + 缓存）
│   │   └── useFilter.ts             # 标签过滤与搜索匹配
│   ├── layouts/                     # 页面布局模板
│   │   ├── DefaultLayout.vue
│   │   └── EmbedLayout.vue          # 嵌入模式（去顶部导航）
│   ├── pages/                       # 路由页面
│   │   ├── index.vue                # 主页导航面板
│   │   └── about.vue                # 项目简介与版本信息
│   ├── utils/                       # 通用工具函数
│   │   ├── request.ts               # 封装 fetch，支持超时与重试
│   │   └── storage.ts               # 本地存储读写（点击计数、偏好设置）
│   └── main.ts                      # 应用入口，注册全局组件
├── docs/                            # 项目文档（详见文档导航）
│   ├── getting-started.md
│   ├── configuration.md
│   ├── deployment.md
│   └── api-reference.md
├── tests/                           # 单元测试与集成测试
│   ├── unit/
│   └── e2e/
├── .env.example                     # 环境变量模板（可配置探测间隔、后端地址）
├── .gitignore
├── index.html                       # 构建入口 HTML
├── package.json
├── tsconfig.json                    # TypeScript 配置
├── vite.config.ts                   # 构建工具配置（Vite）
└── README.md                        # 本文件
```

## 贡献指南

我们欢迎并鼓励社区贡献，包括但不限于新增分类模板、改进探测逻辑、优化移动端体验及完善文档。请遵循以下流程：

1. **查阅 issue 与 project board**：访问 GitHub Issues 确认当前待办任务，避免重复工作。对于较大的功能改动，建议先创建讨论 issue 征询维护者意见。

2. **Fork 仓库并创建特性分支**：从主分支（main）检出新分支，命名规范为 `feature/简短描述` 或 `fix/问题编号`。保持分支粒度适中，单一职责。

3. **本地开发与自测**：执行 `npm run dev` 启动开发服务器，确保修改后页面无报错且功能正常。对于新增配置字段，需同步更新 `docs/configuration.md` 示例。

4. **提交前检查清单**：运行 `npm run lint` 校验代码风格，`npm run test` 通过单元测试。提交信息遵循 Conventional Commits 规范（如 `feat: 添加按点击量排序功能`）。

5. **发起 Pull Request**：描述改动目的、影响范围及测试步骤。PR 至少需要一位维护者审阅通过后方可合并。合并后将会自动触发构建与预览部署。

## 常见问题

**Q1：如何添加或删除外部链接？是否需要重新构建？**

A1：不需要重新构建。所有链接数据存放在 `src/data/links.json` 文件中，直接编辑该 JSON 文件（添加、删除或修改 URL、标签、分类字段）后，开发服务器会自动热重载。生产环境若使用静态导出，则需在修改后重新执行 `npm run build` 并部署生成的 `dist` 目录。若部署在支持服务端渲染或按需读取 JSON 的环境，也可实现完全热更新。

**Q2：域名可用性探测显示“超时”或“拒绝连接”，但浏览器可以直接访问，为什么？**

A2：探测请求由浏览器端发起，受同源策略与 CORS 限制。如果目标服务器未配置允许跨域请求，或者防火墙拦截了 HEAD 方法，探测结果可能为不可达。此时请以实际浏览器访问为准。BajiLink Navigator 的探测结果仅作为参考辅助，并支持手动标记“忽略”特定域名。若需更准确的探测，可配置后端代理（详见 `docs/deployment.md` 中的代理方案）。

**Q3：能否将导航面板嵌入到我现有的后台管理系统或 Wiki 页面中？**

A3：可以。BajiLink Navigator 提供 `EmbedLayout` 布局模式，通过引入构建后的 UMD 脚本或使用 iframe 方式嵌入。推荐使用 UMD 方案以获得更好的样式隔离与交互一致性。具体嵌入代码示例请参考 `examples/embed-demo.html`。嵌入后可通过 URL 参数控制初始分类过滤（如 `?category=realtime`）。

## 许可证

MIT License

Copyright (c) 2026 BajiLink Navigator Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-25 01:31:11
