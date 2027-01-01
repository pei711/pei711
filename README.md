<div align="center">

# 你好，我是张钧沛 👋

### AI Agent 工程化 · Java 后端开发 · 开源贡献者

厦门大学信息学院（特色化示范性软件学院）本科在读，专注构建高可靠的 AI Agent Harness（[CodeFlow-harness](https://github.com/pei711/CodeFlow-harness)）与高并发 Java 后端系统（[邻里药房](https://github.com/pei711/linli-pharmacy)），已向 [OpenClaw](https://github.com/openclaw/openclaw)（累计合并 5 个 PR）、[Headroom](https://github.com/headroomlabs-ai/headroom)、[nanobot](https://github.com/HKUDS/nanobot)、[Dify](https://github.com/langgenius/dify)、[OpenHands](https://github.com/OpenHands/OpenHands) 等开源项目累计合并 **106 个 PR**。

[![Followers](https://img.shields.io/github/followers/pei711?style=for-the-badge&logo=github&label=Follow&color=181717)](https://github.com/pei711?tab=followers)
[![Email](https://img.shields.io/badge/Email-1259636180%40qq.com-0ea5e9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:1259636180@qq.com)

</div>

## 代表项目

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pei711/CodeFlow-harness">CodeFlow-harness</a> · 58 ★ · AI Agent Harness</h3>
      <p>面向本地代码仓库的多任务 Coding Agent 运行时（Python、<code>asyncio</code>、Git Worktree、SRT Sandbox、Context Engine）。支持 Savepoint 改错自动回滚与失败记忆（100 组确定性测试均准确触发）、工作区 Checkpoint 断点续跑（4,160 次对照 P95 从 <code>13.57s</code> 降至 <code>11.66s</code>，90 次安全回放 0 越权），并结合 SWE-bench 50 题与 LLM Judge 迭代分层上下文压缩，任务解决率由 <code>32%</code> 提至 <code>46%</code>，输入 Token 降低 <code>13.44%</code>。</p>
      <a href="https://github.com/pei711/CodeFlow-harness">查看项目 →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pei711/linli-pharmacy">邻里药房</a> · 31 ★ · Java 后端</h3>
      <p>面向高并发抢购与高可用履约的社区药房平台（Spring Boot、MySQL、Redis Lua、Kafka、Caffeine、LangChain4j）。基于 Redis Lua 分桶预占 + MySQL Outbox/Kafka 异步建单与 FEFO 批次行锁扣减（1,000 抢 100 压测零超卖且账实一致）、Caffeine + Redis 两级缓存与 Pub/Sub 广播失效、令牌桶限流与慢调用隔离，将预约 P99 从 <code>3,036 ms</code> 降至 <code>57.25 ms</code>，9 项故障注入均自动恢复无错账。</p>
      <a href="https://github.com/pei711/linli-pharmacy">查看项目 →</a>
    </td>
  </tr>
</table>

## 开源贡献

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/openclaw/openclaw">OpenClaw</a> · 397k+ ★ · 5 个合并 PR</h3>
      <p>消息发送可靠性优化：针对插件响应过慢导致后续消息排队的问题，为各阶段的插件调用独立设置 15 秒超时；发送前再次校验回复是否有效，避免用户更新指令后仍收到过期回复；区分发送失败与发送结果未知，仅在确认消息未发出时重试，避免重复发送。浏览器进程安全回收：解决 OpenClaw 重启后后台残留 Chrome 进程持续占用内存和端口的问题，通过浏览器路径、用户数据目录和调试端口判断 Chrome 是否由 OpenClaw 启动，关闭前再次确认，避免因进程号复用而误关用户自己的浏览器。</p>
      <a href="https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/headroomlabs-ai/headroom">Headroom</a> · 82k+ ★ · 核心 PR #4494</h3>
      <p>将上下文批量压缩重构为单/批统一的保护拦截，防止误压系统提示词与不可变消息；补齐静态 Prompt Cache 前缀保护以避免击穿 KV Cache 命中率，并补充 162 行混合批次边界回归测试。</p>
      <a href="https://github.com/headroomlabs-ai/headroom/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/HKUDS/nanobot">nanobot</a> · 50k+ ★ · 3 个合并 PR</h3>
      <p>按 MCP 服务端能力声明按需发现工具，补全游标分页、防死循环检测与全量拉取后原子注册（<code>#6018</code>、<code>#6019</code>）；对照 WHATWG SSE 规范修复首行 UTF-8 BOM 解析，消除首个流式事件静默丢失（<code>#6050</code>）。</p>
      <a href="https://github.com/HKUDS/nanobot/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/langgenius/dify">Dify</a> · 163k+ ★ · 2 个合并 PR</h3>
      <p>修复 Agent 重放场景下工具调用 ID 不稳定问题以保障回放一致（<code>#43796</code>），并完善 Agent 运行时计费文档导航（<code>#46904</code>）。</p>
      <a href="https://github.com/langgenius/dify/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/OpenHands/OpenHands">OpenHands</a> · 95k+ ★ · 2 个合并 PR</h3>
      <p>在 MCP 请求头校验失败时展示具体错误字段以提升排障体验（<code>#17966</code>），并优化弹窗与技能标签浮层的 Esc 交互顺序（<code>#17967</code>）。</p>
      <a href="https://github.com/OpenHands/OpenHands/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cline/cline">Cline</a> · 72k+ ★ · 2 个合并 PR</h3>
      <p>在已配置 <code>max_output_tokens</code> 时不再将 LiteLLM 旧版 <code>max_tokens</code> 误判为输入上下文预算（<code>#15499</code>），并修复多处 SDK 与示例文档断链。</p>
      <a href="https://github.com/cline/cline/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/assafelovic/gpt-researcher">GPT Researcher</a> · 31k+ ★ · 23 个合并 PR</h3>
      <p>统一加固 10+ 搜索检索器的 <code>query_domains</code> 域名过滤、非正 <code>max_results</code> 边界拦截与载荷解析容错，并补齐文档加载器边界兼容及 LLM 调用失败显式报错。</p>
      <a href="https://github.com/assafelovic/gpt-researcher/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">查看合并记录 →</a>
    </td>
  </tr>
</table>

<sub>截至 2027-01-02 核验：累计向外部开源项目合并 <a href="https://github.com/pulls?q=is%3Apr+author%3Apei711+is%3Amerged+-user%3Apei711">106 个 PR</a>，其余还包括 <a href="https://github.com/CopilotKit/CopilotKit/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">CopilotKit</a>（3 PR）、<a href="https://github.com/vercel/ai/pull/24407">Vercel AI SDK</a>、<a href="https://github.com/PrefectHQ/fastmcp/pull/5570">FastMCP</a> 与 <a href="https://github.com/agentscope-ai/agentscope/pull/3504">AgentScope</a>。</sub>

## 专注方向

- **AI Agent Harness 与运行时** — `asyncio` 多会话并发调度、Git Worktree 隔离修改、SRT Sandbox 最小权限控制、Savepoint 改错自动回滚、失败记忆与断点续跑。
- **上下文治理、MCP 与评测** — 分层上下文压缩、Prompt Cache 静态前缀保护、MCP 能力发现与分页容错、SSE 流式协议可靠性、执行轨迹回放及 SWE-bench / LLM Judge 自动化评测。
- **高并发 Java 后端** — Spring Boot 后端架构、Redis Lua 分桶与高并发库存控制、MySQL 事务隔离/锁机制与 FEFO 联合索引优化、Caffeine + Redis 多级缓存一致性。
- **分布式高可用治理** — MySQL Outbox + Kafka 可靠投递、消费幂等、死信重试、令牌桶限流、有界线程池慢调用隔离、降级兜底与定时对账自愈。
- **开源工程实践** — 聚焦主流 AI Agent 框架的运行时与协议边界缺陷修复、确定性回归测试补充与可复现验证。

## GitHub 数据概览

<div align="center">
  <a href="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-light-mode-only" target="_blank">
    <img src="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-light-mode-only" alt="张钧沛的 GitHub 统计" height="185" />
  </a>
  <a href="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-light-mode-only">
    <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-light-mode-only" alt="公开非 Fork 仓库语言占比" height="185" />
  </a>
</div>

<div align="center">
  <a href="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&theme=calm&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-dark-mode-only" target="_blank">
    <img src="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&theme=calm&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-dark-mode-only" alt="张钧沛的 GitHub 统计" height="185" />
  </a>
  <a href="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&theme=calm&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-dark-mode-only">
    <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&theme=calm&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-dark-mode-only" alt="公开非 Fork 仓库语言占比" height="185" />
  </a>
</div>

<div align="center">
  <a href="https://ghfind.com/u/pei711?ref=badge">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://ghfind.com/api/card/mini/pei711?theme=dark&lang=zh" />
      <img src="https://ghfind.com/api/card/mini/pei711?theme=light&lang=zh" alt="GitHub Roast 评分卡" width="440" />
    </picture>
  </a>
</div>

<div align="center">
  <sub>统计快照核验于 2026-12-16：98 Stars · 503 Commits · 436 Pull Requests · 6 Issues。</sub>
  <br />
  <sub>语言占比基于公开非 Fork 仓库代码量统计（含 Python Agent 运行时及 Java / TypeScript 全栈后端）。</sub>
</div>

## 核心技术栈

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<div align="center">
  <sub>正在寻找 AI Agent 开发 / Java 后端开发实习机会（最快一周到岗 · 每周 5 天 · 可连续实习 6 个月以上），欢迎围绕 Agent 运行时、高并发后端与开源项目交流合作。</sub>
</div>
