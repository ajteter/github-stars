# GitHub Stars 研究助手

[English README](./README.md)

这是一个**公开安全、文档优先**的 GitHub 仓库收藏判断指南，用来决定哪些仓库值得保存、归类、复查或忽略。

这个仓库**不是**个人 stars 导出，也不应该包含账号相关原始数据。它保存的是可复用的判断方法、分类口径和自动化 agent 可用的审阅规则。

## 这个仓库是什么

它帮助人工 reviewer 或自动化 agent 回答：

- 这个仓库值得保存吗？
- 它为什么有价值？
- 它应该放进哪个主分类？
- 它应该 star、忽略、稍后复查，还是只作为参考保存？
- 这个判断有哪些可解释信号？

推荐工作方式是：**偏灵活研究助手**，不是死板分类器。文档提供判断脚手架，但保留品味、上下文和探索空间。

## 这个仓库不是什么

这个仓库不应包含：

- 原始 GitHub stars 导出
- 私有 GitHub list ID 或 repository node ID
- 个人账号标识
- 带 token 的脚本或 `.env` 文件
- 推荐流、浏览历史或书签原始痕迹
- 私有自动化运行日志

如果以后加入自动化脚本，私有数据应保存在本地 ignored cache 中，只提交泛化后的规则或脱敏摘要。

## 文档

| 文件 | 用途 |
| --- | --- |
| [`AGENTS.md`](./AGENTS.md) | 给 agent 在本仓库工作的说明 |
| [`profile.md`](./profile.md) | 高层兴趣画像与偏好模型 |
| [`collection-policy.md`](./collection-policy.md) | 判断保存/忽略/复查的灵活策略 |
| [`scoring-rubric.md`](./scoring-rubric.md) | 处理模糊仓库时的轻量评分框架 |
| [`automation-prompt.md`](./automation-prompt.md) | 可直接给自动化 reviewer 使用的 prompt |

## 核心理念

好的 GitHub 收藏不是囤货，而是保存未来可能有用的工具、参考、结构和想法。

一个仓库通常在具备以下至少一种特征时值得保存：

1. **实际用途**：能解决真实问题，或自动化烦人的工作。
2. **战略相关性**：和 AI agents、开发工具、基础设施、数据、安全、自托管等方向相关。
3. **想法密度**：包含值得学习的架构、模式、prompt、数据集或工作流。
4. **执行质量**：实现清晰、文档扎实、维护活跃，或设计特别锋利。
5. **未来选择权**：今天不一定用，但以后构建/研究时可能很有价值。

## 建议工作流

审阅候选仓库时：

1. 阅读仓库名、描述、README、topics、活动情况和示例。
2. 找出保存它的最强理由。
3. 检查它是否和已有工具重复。
4. 做出一个判断：
   - save
   - ignore
   - revisit later
   - save only as reference
5. 如果判断不明显，记录一句简短理由。

## 主分类模型

使用宽泛分类，不使用脆弱标签：

- AI / LLM
- Agents & Automation
- DevTools & CLI
- Infra / Networking / Self-Hosting
- Frontend / UI / Design
- Data / API / Scraping
- Security / Privacy
- Research / Learning / Awesome
- Finance / Markets / Analysis
- Miscellaneous useful references

这些分类是灵活的。一个 repo 可以属于多个分类；主分类应解释“为什么保存它”。

## 横向维度 list

有些 list 不是主分类，而是横向维度。一个 repo 可以同时属于一个主分类和一个或多个横向 list。

### Server-deployable

**Server-deployable** 用于标记那些可以合理部署为长期运行服务、后端、托管 API、worker、dashboard 或自托管应用的仓库。

正向信号包括：

- 明确的 self-hosting 或部署说明
- Docker / Compose / container image
- Kubernetes / Helm / systemd / VPS 相关文档
- server、backend、API、daemon、worker、dashboard runtime
- Cloudflare Workers 或其他 serverless 部署路径
- reverse proxy、storage、database、auth、monitoring 集成

不要仅仅因为一个 repo 技术上能放进容器里，就把它加入 **Server-deployable**。纯 library、纯 CLI、本地桌面应用、模板、awesome list、prompt pack、纯文档仓库，除非它本身提供可部署服务，否则不应打这个标签。

适合加入的例子：

- 自托管 dashboard，同时也属于 Infra / Self-Hosting
- AI gateway，同时也属于 AI / LLM
- API proxy，同时也属于 DevTools & CLI 或 Data / API / Scraping
- Cloudflare Worker 服务，同时也属于 Infra / Self-Hosting

## 隐私说明

这个仓库应保持公开安全。不要加入个人 GitHub 导出、私有 list 名称、内部 GitHub ID、账号相关自动化日志或 token。