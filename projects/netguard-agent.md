# NetGuard-Agent｜智网护航

**面向 AI Agent 的执行安全与动态风险治理系统**

NetGuard-Agent 面向具备工具调用和文件操作能力的 AI Agent，围绕任务授权、风险判断、受控执行、文件变化追踪和审计回放，构建可检查、可追溯的执行治理链路。

**个人角色：核心开发 / 架构设计｜技术栈：Python、Streamlit、PolicyEngine、SandboxExecutor、FileChangeTracker、SQLite AuditStore**

## 核心问题

Agent 能够调用工具并执行多步骤任务后，应用系统需要回答几个关键问题：当前任务是否获得授权、操作是否符合策略、文件实际发生了什么变化，以及执行过程能否被复核。

NetGuard-Agent 将这些环节组织为一条统一的受控执行流程。

## 核心架构

`DeterministicAgent → Broker → PolicyEngine → SandboxExecutor → FileChangeTracker → SQLite AuditStore`

| 组件 | 职责 |
| --- | --- |
| DeterministicAgent | 生成待执行的操作请求 |
| Broker | 统一接入请求并协调执行流程 |
| PolicyEngine | 根据任务与操作规则进行策略评估 |
| SandboxExecutor | 在指定工作区内执行受控文件操作 |
| FileChangeTracker | 记录操作前后文件状态，计算 SHA-256 并分析差异 |
| SQLite AuditStore | 保存审计事件，支持执行记录回放 |

## 已验证能力

- 将任务请求、授权判断、策略结果、执行结果和审计记录关联起来。
- 在指定工作区内执行受控文件操作。
- 记录文件操作前后的 SHA-256 状态，并对文本差异进行追踪。
- 将执行事件写入 SQLite，支持审计与回放。
- 在 LIVE 模式下，将真实文件哈希与审计记录核对；Diff 内容与磁盘文件逐行核验一致。

## 竞赛版测试结果

**30 / 30 end-to-end tests passed** 单智能体核心链路端到端测试

**101 / 101 browser tests passed** 六个业务页面浏览器测试

以上数据对应竞赛版单智能体演示链路及其测试范围，不代表多智能体治理或完整生产级运行时安全认证已经完成。

## 技术栈

Python · Streamlit · Deterministic Agent · Broker · PolicyEngine · SandboxExecutor · FileChangeTracker · SHA-256 · SQLite AuditStore

## 个人贡献

参与系统架构设计与核心开发，围绕 Agent 工具调用安全组织授权、策略评估、隔离执行、文件变化核验和审计存储模块，推进竞赛版核心链路实现与测试验证。
