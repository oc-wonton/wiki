# Grok Bot 的开源替代品

> 核验时间：2026-12-03。重点比较持久电脑、记忆、定时任务、跨应用连接、多 Agent 和审批，而非只比较聊天能力。

## 结论

- **Rakazo** 是目前产品形态最接近 Grok Bot 的开源替代品：自托管、持久 Agent、每 Bot 电脑、浏览器/终端/文件、记忆、Routine、应用连接、MCP、多 Bot 协作、移动端和 Web。
- **Munder Difflin** 是更轻量的本地多 Agent 办公室：本机 CLI 进程、共享文件式记忆、任务板、定时/ webhook、预算和审批；不等于每用户一台持久云 VM，也不以跨 SaaS 浏览器自动化为核心。
- **OpenClaw** 更适合自有基础设施、消息渠道和长期个人 Agent；Computer Use/每 Bot 桌面产品化弱于 Rakazo，但编排、渠道、自托管和可控性更成熟。
- **Paperclip** 更像 Agent 管理层：组织结构、任务、预算、审批、Skill 和连接治理；不是直接替代带云电脑的个人 Bot。

## Rakazo

- 仓库：https://github.com/elie222/rakazo
- 许可证：Apache-2.0
- 核验提交：`70459759bdf4d4584d3084d72b68929131bb2760`
- README 明确称其为 Grok Bot 的自托管替代品，并列出 Memory、Routines、Computer/browser、私有/团队电脑、Docker/云 Sandbox、群聊、子 Agent、语音和应用连接。
- 每个 Bot 可有浏览器、Terminal、文件和桌面；Routine 可由计划、邮件或 webhook 触发。
- 本地 Docker 模式把 Bot 电脑运行成独立 sibling containers 和 per-bot networks；也支持 E2B、Daytona 等远程电脑提供商。
- 截至核验时约 10.9k stars，v0.18.0，项目创建于 2026-08，变化很快，仍应视为 beta。
- 核心运行时是 TypeScript monorepo：Web/Desktop/Mobile 客户端连接 Hono API；Postgres 持久化用户、Bot、消息、Memory、Routine、审批和审计；Graphile Worker 负责唤醒与后台任务；默认 Agent runtime 为 Pi。Agent 运行在 API/Worker 中，Computer 只承载桌面、浏览器、Shell 和文件环境。
- 每个 Space 默认一台 **Team Computer**：多个 Bot 共享容器、OS 用户、Shell/X11、Workspace 与安装工具，但各有独立 X display、Chrome 进程和持久浏览器 Profile/Cookie。Bot 目录和 Profile 不是安全边界；需要隔离时必须给 Bot 使用 **Private Computer**。Computer 生命周期由内部 supervisor 管理，API 不直接持有无限制 Docker socket。
- 内容加密覆盖消息、事件、压缩摘要和 Memory；凭据始终加密。新凭据使用带 per-record salt 和 row-bound AAD 的 versioned AES-GCM；对象存储中的 Home 与 artifact 上传前在服务器端加密。
- 审批支持 Never ask、Auto 和 Ask，但 Block rule 与安全检查始终生效，购买始终要求真人审批；无人值守任务无法取得审批时拒绝购买。
- 安全边界：restricted egress 只阻止宿主机、私网和云 metadata，不阻止公网；浏览器或 shell 仍可向任意公网地址外发数据。自动审批模型也不是安全边界。使用时必须保持最小权限、独立凭据和人工审批。
- 自托管基线约 2 vCPU/4 GB RAM；Rakazo 本体约 1 GB，每个运行中的 Bot computer 默认上限 2 GB RAM、2 CPU。并发 Bot 多时应增加内存或改用远程 computer provider。

固定证据：
- 定位与功能：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/README.md#L12-L37
- 电脑、协作、Routine、连接器：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/README.md#L43-L94
- 自托管与 Sandbox provider：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/README.md#L102-L147
- 凭据与 MCP 配置：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/README.md#L149-L178
- 固定提交：https://github.com/elie222/rakazo/commit/70459759bdf4d4584d3084d72b68929131bb2760
- Team/Private Computer 隔离语义：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/computer-runtime.md#L38-L59
- Computer 与 Agent runtime 分离：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/computer-runtime.md#L3-L13
- Docker computer 网络边界：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/self-host-docker-computers.md#L41-L52
- 存储与加密：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/self-host-storage.md#L30-L43
- Bot Home 与凭据：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/self-host-storage.md#L83-L89
- 审批模式：https://github.com/elie222/rakazo/blob/70459759bdf4d4584d3084d72b68929131bb2760/docs/self-host-models.md#L56-L68

## Munder Difflin

- 仓库：https://github.com/HarnessMD/munder-difflin
- 许可证：MIT（素材另有署名许可）
- 核验提交：`5e2269756a3b61a804a6c1c9be0f6350dd1953d3`
- 桌面应用，在用户本机运行 Claude Code、Codex、Gemini CLI、Grok 等真实 CLI；Agent、记忆和任务以本地文件保存。
- 多 Agent 通过本地 git hive、mailbox 和任务板协作，带 Ask me、循环/错误/预算熔断。
- 有 schedule、webhook、Slack、MCP 和 Skill，但主要是本地 Agent 编排，不是 Grok Bot 式托管云电脑平台。
- 截至核验时约 10.4k stars，README 标 v0.6.0，仍需自行构建且安装包未签名。

固定证据：
- 本地模型与数据边界：https://github.com/HarnessMD/munder-difflin/blob/5e2269756a3b61a804a6c1c9be0f6350dd1953d3/README.md#L24-L38
- 多 Agent、记忆、审批和预算：https://github.com/HarnessMD/munder-difflin/blob/5e2269756a3b61a804a6c1c9be0f6350dd1953d3/README.md#L65-L87
- Schedule、webhook、MCP、密钥：https://github.com/HarnessMD/munder-difflin/blob/5e2269756a3b61a804a6c1c9be0f6350dd1953d3/README.md#L89-L109
- 构建和未签名风险：https://github.com/HarnessMD/munder-difflin/blob/5e2269756a3b61a804a6c1c9be0f6350dd1953d3/README.md#L111-L135
- 固定提交：https://github.com/HarnessMD/munder-difflin/commit/5e2269756a3b61a804a6c1c9be0f6350dd1953d3

## 选型建议

- 要“开源 Grok Bot”完整体验：先隔离试用 **Rakazo**。
- 要本机可视化多 Agent 办公室：试 **Munder Difflin**。
- 已有 OpenClaw：不要迁移主系统，优先把 Rakazo 当作 Computer Use/持久桌面的隔离 spike，比较登录隔离、恢复、审批、成本和页面变动后的稳定性。
- 要治理大量 Agent：在执行层之上评估 **Paperclip**，不要把它误当成云电脑替代品。
