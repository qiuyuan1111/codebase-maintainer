# 【项目二】CodebaseMaintainer — 长程代码库维护智能体框架

【技术栈】：Python、Agent Orchestrator、Context Budgeting、分层记忆缓存（Working/Episodic/Semantic）、Checkpoint & Resume、工具安全沙箱

---

【项目描述】：
面向**代码库长期维护与渐进式重构**场景的Agent框架，核心解决**长周期任务中context溢出、跨会话记忆丢失、工具调用副作用不可控、多轮迭代重复I/O**等痛点。Agent在三天工作流中自主完成：代码探索→质量分析→重构规划→进度回顾，并支持一周后跨会话上下文恢复，零重复执行；适配代码审计、技术债务清理、遗留系统重构等真实业务场景。

【核心贡献】：

1. 【架构设计】**工具编排 + 上下文注入架构**：基于 **FunctionCallAgent** 范式统一模型接入层（`HelloAgentsLLM`）、工具注册层（`ToolRegistry`：`MemoryTool`/`NoteTool`/`TerminalTool`）、状态管理层（`ContextBuilder` + `ContextPacket`）和执行逻辑（`CodebaseMaintainer` Agent）；支持 **Working / Episodic / Semantic** 3种记忆维度，Agent调用记录按 **项目/会话/类型** 三维落盘至文件系统（JSON笔记 + SQLite事件存储），保证任务可追溯与可恢复。

2. 【上下文治理】**Token预算裁剪 + 重要性阈值过滤**策略：通过 `ContextConfig(max_tokens=4000, reserve_ratio=0.15, min_relevance=0.2, enable_compression=True)` 动态压缩上下文，按 high/medium/low 三级重要性分桶，low级别优先裁剪，medium级别摘要压缩，保留high级别 + 15%预算给新输入；**长对话（50轮+）** 场景平均prompt从 ~6000 tokens 压至 ~2600 tokens（下降 **57%**），关键信息零丢失，有效控制长对话成本与延迟。

3. 【记忆优化】**三级分层记忆缓存**：记忆按生命周期分为 **Working（会话级，60min TTL，JSON文件）→ Episodic（事件序列，SQLite持久化）→ Semantic（概念知识，向量存储）**，通过 **时域淘汰 + 重要性评分** 机制自动回收冗余内容；跨会话 **follow-up重复代码分析操作** 从 3次完整扫描降至 1次增量检查（降幅 **67%**），大幅降低重复I/O与LLM调用开销。

4. 【容错与恢复】**NoteTool持久化 + ContextBuilder历史重建**方案：关键状态（代码分析结论、TODO列表、已修复问题）通过 `note_tool.run({"action": "summary"})` 全量恢复，`ContextBuilder` 自动加载历史笔记重建 `ContextPacket`；覆盖 **会话中断、workspace变更、长时间隔（7天+）** 3种异常场景，恢复后精准定位上次进度，零误执行，保证长周期任务鲁棒性。

5. 【安全与可控】**沙箱隔离 + 四层安全链**：构建 **工作区隔离（TerminalTool workspace限制）→ 路径白名单 → 超时熔断（60s timeout自动kill）→ NoteTool操作审计日志**，所有命令执行均在沙箱workspace内，只允许读操作（find/ls/grep/cat/wc等）；关键指标 **TerminalTool调用成功率** 达 **100%**，NoteTool创建/更新操作全量可审计，无越权访问，实现工具调用全链路可控。

6. 【评测体系】**四维独立标准化评测体系**：拆分为 **代码覆盖率 / 上下文压缩率 / 记忆召回率 / 恢复准确率** 四维独立评测，分别验证 **端到端代码分析功能完整性、prompt裁剪效率、跨会话记忆精准度、断点状态恢复正确性**；通过 **四维独立评分 + generate_report() 综合报告聚合** 避免单一分数掩盖模块差异，实现可量化的效果评估，区分不同维度缺陷来源。
