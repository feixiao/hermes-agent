# Harness 核心设计总结：工程痛点与架构解法速览

> **文档定位**：基于 `docs/harness/` 全部 7 篇架构与实施文档提炼的一页式设计总览，按五大工程维度梳理 Hermes Agent Harness 的核心架构设计、所解决的实际开发痛点、关键实现红线与反直觉工程决策。

核心思想是将 LLM 视为无状态的概率推理内核（CPU ALU），而将 Harness 作为 **Agent OS Kernel（“缰绳工程”）**——不写死僵化流程，而是用确定性状态机、硬边界与结构化反馈回路约束并放大模型的自主探索能力。

---

## 一、编排内核与状态一致性

| 解决的工程痛点 | 核心设计 | 关键实现与红线 | 参考文档 |
|---|---|---|---|
| 多前端（CLI / TUI / Desktop / IDE / 25+ IM）各自拼 Prompt、处理中断与裁剪上下文，导致行为分叉、缓存击穿 | **单核窄腰（Narrow Waist）** | 上层入口薄化为协议转换与渲染适配；核心回合状态机收敛至单一平台无关内核（`AIAgent` + `agent/conversation_loop.py`）；通过 `scripts/boundary_lint.py` 强制守护单向依赖，严禁内核反向依赖边缘 | [harness-developer-notes.md](./harness-developer-notes.md) |
| 简单 `while True` 遇到中途打断、空响应、Thinking-only 循环或异常崩溃，遗留悬空 `tool_call` 导致后续 API 报 `400` | **9 步同步回合状态机 + 三大不变式** | ① 严格角色交替与 `tool_call_id` 1:1 闭合；② **Persist-Before-Execute**（产生外部副作用前先将 `assistant(tool_calls)` 写入 SQLite WAL，断电重启可还原现场）；③ **Discard-on-Interrupt**（中断丢弃残缺文本，已发出的 `tool_calls` 必须合成结构化取消 `tool` 消息闭合链条） | [01_core_loop_and_quickstart.md](./01_core_loop_and_quickstart.md) |
| 直接将厂商私有消息格式落盘，导致会话中途切换模型（如 Claude $\rightarrow$ GPT / DeepSeek）报参数冲突 | **规范中间表示（Canonical IR）** | 存储层仅保存标准角色（`system`/`user`/`assistant`/`tool`）与统一工具结构，入库前由 `think_scrubber.py` 剥离 `<think>` 标签；仅在 `turn_request_assembly.py` 出站前按目标 Provider 动态转换 | [04_providers_gateway_disaster_recovery_and_security.md](./04_providers_gateway_disaster_recovery_and_security.md) |

---

## 二、前缀缓存保活与上下文治理

| 解决的工程痛点 | 核心设计 | 关键实现与红线 | 参考文档 |
|---|---|---|---|
| 向 System Prompt 拼接实时时间戳、设备状态、临时子目录或中途重载记忆，击穿云端 KV Prefix Cache（费用翻倍、TTFT 激增） | **三层提示词分离 + 启动冻结** | **Layer 1** 进程级绝对静态基座；**Layer 2** 会话启动一次构建即冻结（对云同步目录使用 5s 守护线程超时防启动假死）；**Layer 3** 动态状态、子目录局部规则与预算告警全部经 `turn_iteration_prep.py` 走当轮 `user` / `tool` **旁路通道**，绝不回改 `system_prompt` | [02_prompt_context_and_memory.md](./02_prompt_context_and_memory.md) |
| 长程任务大工具输出撑爆窗口、触发“中间迷失”；传统逐轮摘要贵且慢，辅助模型超时直接导致主会话挂死 | **两级上下文压缩引擎** | ① **零 LLM 增量微压缩**（`micro_compaction.py`）：就地折叠旧工具大输出，保留头尾与元信息，**严禁删除消息节点**破坏 `tool_call_id` 配对；② **4 阶段深度压缩**（75%~85% 触发，`context_compressor.py`）：锁定 Head/Tail $\rightarrow$ 无模型预剪枝 $\rightarrow$ **至多 1 次**辅助模型结构化总结（超时/限流立即降级为**确定性滑动窗口截断**）$\rightarrow$ 缝合并清理切割边界孤儿工具对 | [02_prompt_context_and_memory.md](./02_prompt_context_and_memory.md) |

---

## 三、四层温度记忆与自演进闭环

| 解决的工程痛点 | 核心设计 | 关键实现与红线 | 参考文档 |
|---|---|---|---|
| 纯向量库 RAG 难以精确匹配文件名/错误码，每轮强制注入既污染注意力又破坏缓存；长期记忆无限膨胀 | **四层温度记忆模型** | **热**：当前窗口；**温**：**有界 Markdown**（`MEMORY.md` $\le$ 2200 字符、`USER.md` $\le$ 1375 字符，倒逼模型通过 `patch`/`remove` 淘汰合并旧知识；写入立即落盘但**不改当前会话冻结前缀**；配跨进程文件锁、审批条目锚定防并发误覆盖与防记忆投毒扫描）；**冷**：SQLite **FTS5 BM25** 按需检索 + 辅助模型摘要（闲置 0 Token）；**外部**：最多激活 1 个外部插件槽位 + `_redact_for_provider` 出站脱敏 | [harness-developer-notes.md](./harness-developer-notes.md) |
| 外部记忆服务（Honcho / Mem0 等）网络挂死，Python 线程池无法强杀线程导致主会话雪崩卡死 | **`_StuckCallGate` 5 参数熔断网关** | `8s` 预取硬超时、`30s` 判定卡死、连续卡死 `4` 次自动闭锁、每 `60s` 放行 1 次探测、挂起线程上限 `16`；超阈值直接旁路跳过外部记忆，保障主会话永不阻塞 | [source-code-reading-roadmap.md](./source-code-reading-roadmap.md) |
| 复杂排障经验无法沉淀导致重复试错；若无节制生成技能又会撑爆系统提示词 | **异步技能演进 + 软归档状态机** | 回合结束由 `turn_finalizer.py` 后台克隆历史快照异步触发 `curator.py` 提炼 `SKILL.md`（不阻塞主响应）；仅向提示词暴露 L0 索引；维护 `Active -> Stale (14d) -> Archived (30d)` 自动淘汰闭环 | [harness-deep-dive.md](./harness-deep-dive.md) |

---

## 四、工具调度、认知卸载与子智能体隔离

| 解决的工程痛点 | 核心设计 | 关键实现与红线 | 参考文档 |
|---|---|---|---|
| 无状态外部工具与有状态内核工具混杂导致强耦合；依赖环境抖动误删工具；并发工具乱序入栈破坏缓存与契约 | **双轨调度 + 原序重排 + 串行屏障** | **公开注册轨**（`tools/registry.py`）：导入期 `@registry.register` 零反向依赖自注册 + 依赖检查防抖（30s TTL / 60s 失败宽限）；**内联拦截轨**（`agent/inline_tool_executors.py`）：表驱动直连 `AIAgent` 内部状态（`todo`/`memory`/`session_search`/`clarify`/`delegate_task`）。线程池并发后**严格按原始 `tool_calls` 索引重排**，`clarify` 作串行屏障，所有异常软封装为结构化错误 JSON 回传模型自愈 | [03_tools_execution_and_subagents.md](./03_tools_execution_and_subagents.md) |
| 批处理几十个文件需要几十轮 ReAct 往返，耗时长、成本高且中间原文迅速撑爆上下文 | **编程式认知卸载（PTC）** | 模型通过 `execute_code` 编写 Python 脚本在剥离秘钥的子进程（`code_kernel.py`）中运行，经本地 Unix Domain Socket RPC 批处理调用白名单工具并本地聚合，仅输出最终结论。硬护栏：`SANDBOX_ALLOWED_TOOLS` 白名单、单脚本最多 `50` 次 RPC、`50KB` 输出按 **40% 头 + 60% 尾** 截断并溢出落盘 | [03_tools_execution_and_subagents.md](./03_tools_execution_and_subagents.md) |
| 高噪探索污染主上下文、多子智能体改代码互相踩踏、固定总时长超时误杀长任务、递归派生耗尽资源 | **子智能体四重隔离** | ① 独立 `messages` 上下文（复用静态前缀缓存）；② **Git Worktree** 独立工作区与临时分支；③ **心跳停滞看门狗**（按无进展判死而非固定总时长）；④ `_delegate_depth` $\le 2$ 递归深度熔断，达阈值后从子智能体可用工具集中**物理移除** `delegate_task` | [03_tools_execution_and_subagents.md](./03_tools_execution_and_subagents.md) |

---

## 五、底层稳定性、多端并发权威与纵深安全

| 解决的工程痛点 | 核心设计 | 关键实现与红线 | 参考文档 |
|---|---|---|---|
| 流式输出中断时监控线程跨线程直接 `sock.close()`，引发 FD 复用竞态（新开的 SQLite 连接复用同一 FD 后被残留 SSL BIO 清理写坏） | **FD 安全的 `sock.shutdown(SHUT_RDWR)` 强杀** | 监控线程仅调用 `shutdown(SHUT_RDWR)` 唤醒阻塞在 `recv()` 的工作线程，由工作线程捕获取消状态并自行 `close()`，彻底杜绝 FD 复用竞态 | [04_providers_gateway_disaster_recovery_and_security.md](./04_providers_gateway_disaster_recovery_and_security.md) |
| CLI / Desktop / IDE / IM 多端直写 SQLite 引发 `database is locked`、挂起进程恢复后状态脑裂、多 Bot 群聊互相触发自环 | **`gateway.sock` 单写权威 + Epoch 栅栏** | 写操作收敛至单一 Unix Socket 网关；会话所有权分配单调递增的 `runtime_epoch`，老纪元延迟写入被直接丢弃；入站配 `bot_loop_guard.py` 抑制自环与忙碌态仲裁 | [04_providers_gateway_disaster_recovery_and_security.md](./04_providers_gateway_disaster_recovery_and_security.md) |
| 断电或云盘同步导致 SQLite / FTS5 损坏（`database disk image is malformed`）使整个服务瘫痪 | **SQLite WAL + 两级容灾自愈** | **Tier 1**（FTS5 局部损坏）：降级 `LIKE` 并在线 `rebuild`；**Tier 2**（主库物理损坏）：关闭前必设 **`SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE`** 防止自动 WAL Checkpoint 二次覆盖损坏页，随后重命名隔离为 `.corrupt.<ts>`、内存日志转储 `.jsonl` 救援并秒建新库 | [harness-developer-notes.md](./harness-developer-notes.md) |
| 网页或文档夹带 Prompt Injection 诱导模型执行删库、覆写系统文件或打印环境变量窃取 API Key | **8 层纵深防御体系** | L1 输入威胁扫描 $\rightarrow$ L2 外部规则注入清洗 $\rightarrow$ L3 **不可绕过的 `HARDLINE_PATTERNS`**（即使免确认模式仍拦截 `rm -rf /` 等）$\rightarrow$ L4 人机 Diff 审批（超时默认失败关闭）$\rightarrow$ L5 多后端沙箱隔离 $\rightarrow$ L6 子进程 `clean_env()` 彻底剥离父进程秘钥 $\rightarrow$ L7 回执脱敏与截断 $\rightarrow$ L8 审计遥测 | [04_providers_gateway_disaster_recovery_and_security.md](./04_providers_gateway_disaster_recovery_and_security.md) |

---

## 六、五条反直觉的关键工程决策

1. **有界记忆优于无限记忆**：强制 `MEMORY.md`（2200 字符）与 `USER.md`（1375 字符）硬上限，迫使模型写入前主动压缩和淘汰过时条目，维持高信噪比。
2. **记忆写盘与提示词生效解耦**：当前会话中写入温记忆立刻持久化落盘，但绝不回改当前已冻结的 `system_prompt`（在下一次会话启动加载进 Layer 2），用极小延迟换取 100% 前缀缓存命中。
3. **所有高阶智能组件都必须具备确定性降级**：辅助模型压缩超时 $\rightarrow$ 确定性滑动窗口截断；FTS5 索引损坏 $\rightarrow$ `LIKE` 降级；外部记忆卡死 $\rightarrow$ 熔断跳过；绝不让外围“聪明模块”成为主回路的单点故障。
4. **并发执行结果绝不能按完成顺序入栈**：无论线程池哪个任务先返回，回填 `tool` 消息都必须严格对齐模型请求的原始 `tool_calls` 索引顺序，保障序列确定性与缓存稳定。
5. **底层系统级细节决定生产可用性**：跨线程中断用 `sock.shutdown(SHUT_RDWR)` 而非 `close()`、隔离坏库前开启 `SQLITE_DBCONFIG_NO_CKPT_ON_CLOSE`、子进程前用 `clean_env()` 剥离凭据，都是避免灾难性隐蔽故障的硬红线。

---

## 配套文档导航

- [AI Agent Harness 架构与工程实现全景总纲 (`harness-deep-dive.md`)](./harness-deep-dive.md)
- [Harness 开发者实施手册 (`harness-developer-notes.md`)](./harness-developer-notes.md)
- [源码学习与阅读规划指南 (`source-code-reading-roadmap.md`)](./source-code-reading-roadmap.md)
- [卷一：核心编排回路与快速上手指南 (`01_core_loop_and_quickstart.md`)](./01_core_loop_and_quickstart.md)
- [卷二：提示词工程、上下文压缩与多层记忆体系 (`02_prompt_context_and_memory.md`)](./02_prompt_context_and_memory.md)
- [卷三：工具系统、编程式代码卸载与子智能体编排 (`03_tools_execution_and_subagents.md`)](./03_tools_execution_and_subagents.md)
- [卷四：多模型适配、网关单写权威、容灾自愈与纵深防御 (`04_providers_gateway_disaster_recovery_and_security.md`)](./04_providers_gateway_disaster_recovery_and_security.md)
