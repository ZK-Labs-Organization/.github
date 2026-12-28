# ZK-Labs Organization

> **Evidence-Driven, Deterministic & Controlled Software Systems**  
> 聚焦确定性计算、证据约束智能、受控执行运行时与行业数字化工具的工程实践组织。

## 项目矩阵（Project Matrix）

| 仓库 | 定位 | 核心技术栈 | 工程特性 |
| :--- | :--- | :--- | :--- |
| **[zk-wafermind-x](https://github.com/ZK-Labs-Organization/zk-wafermind-x)** | **WaferMind X** · 晶圆划片良率分析与异常复核智能体 | Python 3.11+ (stdlib core), SQLite/MySQL, Ollama/LLM | 精确有理数核算、阶段隔离封存、同片正反证明、双层失效传播 |
| **[zk-jianxi](https://github.com/ZK-Labs-Organization/zk-jianxi)** | **简析智评** · 证据约束型简历分析与教学洞察平台 | Python (FastAPI), Vue 3 + Vite, SQLite/MySQL | 多格式解析、可信度护栏、角色隔离、本地离线回退 |
| **[zk-agent-platform](https://github.com/ZK-Labs-Organization/zk-agent-platform)** | **ThreshCore** · 受控运维处置运行时 | Java 17 (Spring Boot / MyBatis / Spring AI), Vue 3, MySQL 8 | Plan-Preview-Approval-Execute-Verify-Recover-Audit 闭环 |
| **[zk-library](https://github.com/ZK-Labs-Organization/zk-library)** | **图书定位与巡架小程序** · 高校馆藏盘点微信小程序 | Taro 4, React 18, TypeScript, Zustand | 扫码上架、单格巡架、书库盘点、本地/远程双模式 API |

---

## 组织级工程规范（Engineering Standards）

所有进入 `ZK-Labs-Organization` 的项目遵循统一的企业级研发治理基线：

1. **自动化质量门禁（CI/CD）**：所有主干分支变更均需经过类型检查、单元测试、构建验证及静态安全扫描（CodeQL）。
2. **密钥与环境隔离**：严禁将 `.env`、密钥、生产凭据提交进仓库；每个项目必须提供 `.env.example` 与本地离线/测试回退路径。
3. **契约与边界先行**：核心架构、接口契约（`docs/API.md`）与权限矩阵（`CODEOWNERS`）随代码同步演进。
4. **可审计的发布与回滚**：每个可交付仓库均维护 `RELEASE.md`，明确前置检查、冒烟验证清单与分钟级回滚方案。
5. **5 分钟本地可运行**：提供清晰的 `README.md` 与一键启动脚本，确保新协作者可快速复现开发环境。