<div align="center">

# Hi, I'm Junpei Zhang 👋

### AI Agent Engineering · Java Backend · Open-Source Contributor

CS / Communication Engineering undergrad at Xiamen University, building reliable AI agent harnesses ([CodeFlow-harness](https://github.com/pei711/CodeFlow-harness)) and high-concurrency Java backend systems ([Linli Pharmacy](https://github.com/pei711/linli-pharmacy)), with **94 merged PRs** across open-source projects including [Headroom](https://github.com/headroomlabs-ai/headroom), [nanobot](https://github.com/HKUDS/nanobot), [Dify](https://github.com/langgenius/dify), and [OpenHands](https://github.com/OpenHands/OpenHands).

[![Followers](https://img.shields.io/github/followers/pei711?style=for-the-badge&logo=github&label=Follow&color=181717)](https://github.com/pei711?tab=followers)
[![Email](https://img.shields.io/badge/Email-1259636180%40qq.com-0ea5e9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:1259636180@qq.com)

</div>

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pei711/CodeFlow-harness">CodeFlow-harness</a> · 58 ★ · AI Agent Harness</h3>
      <p>Multi-session Coding Agent runtime in Python (<code>asyncio</code>, Git Worktree, SRT Sandbox, Context Engine). Features Savepoint auto-rollback with failure memory (100 deterministic tests), Workspace Checkpoint/Resume (P95 latency <code>13.57s → 11.66s</code> across 4,160 runs; 90 replays, 0 escapes), and SWE-bench 50-task evaluation raising solve rate <code>32% → 46%</code> with <code>-13.44%</code> input tokens.</p>
      <a href="https://github.com/pei711/CodeFlow-harness">Explore project →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/pei711/linli-pharmacy">Linli Pharmacy (邻里药房)</a> · 31 ★ · Java Backend</h3>
      <p>High-concurrency community pharmacy platform (Spring Boot, MySQL, Redis Lua, Kafka, Caffeine, LangChain4j). Built sharded Lua stock pre-allocation + Outbox/Kafka async ordering with FEFO batch locking (1,000-for-100 stress test, zero overselling), two-level caching with Pub/Sub invalidation, and slow-call isolation reducing P99 <code>3,036 ms → 57.25 ms</code> with self-healing across 9 fault injections.</p>
      <a href="https://github.com/pei711/linli-pharmacy">Explore project →</a>
    </td>
  </tr>
</table>

## Open-source contributions

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/headroomlabs-ai/headroom">Headroom</a> · 82k+ ★ · Core PR #4494</h3>
      <p>Unified single and batch compression protection guards so system prompts and immutable messages are never compressed, enforced static Prompt Cache prefix checks to prevent KV-cache misses, and added 162 lines of mixed-batch regression tests.</p>
      <a href="https://github.com/headroomlabs-ai/headroom/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/HKUDS/nanobot">nanobot</a> · 50k+ ★ · 3 merged PRs</h3>
      <p>Implemented capability-aware MCP discovery for resource/prompt-only servers, cursor pagination with cycle guards and atomic tool registration (<code>#6018</code>, <code>#6019</code>), and a WHATWG SSE UTF-8 BOM fix preserving the first streamed event (<code>#6050</code>).</p>
      <a href="https://github.com/HKUDS/nanobot/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/langgenius/dify">Dify</a> · 163k+ ★ · 2 merged PRs</h3>
      <p>Preserved stable tool-call IDs during agent execution replay (<code>#43796</code>) and improved E2B runtime metering documentation in agent docs (<code>#46904</code>).</p>
      <a href="https://github.com/langgenius/dify/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/OpenHands/OpenHands">OpenHands</a> · 95k+ ★ · 2 merged PRs</h3>
      <p>Surfaced header-specific MCP validation errors for clearer diagnostics (<code>#17966</code>) and refined Escape-key popover/modal interaction handling (<code>#17967</code>).</p>
      <a href="https://github.com/OpenHands/OpenHands/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cline/cline">Cline</a> · 72k+ ★ · 2 merged PRs</h3>
      <p>Stopped legacy LiteLLM <code>max_tokens</code> values from being misread as input context budgets when <code>max_output_tokens</code> is configured (<code>#15499</code>), plus SDK/package doc fixes.</p>
      <a href="https://github.com/cline/cline/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/assafelovic/gpt-researcher">GPT Researcher</a> · 31k+ ★ · 16 merged PRs</h3>
      <p>Hardened 10+ search retrievers with consistent <code>query_domains</code> filtering, non-positive <code>max_results</code> guards, payload parsing safety, document loader edge cases, and explicit LLM failure logging.</p>
      <a href="https://github.com/assafelovic/gpt-researcher/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">View contributions →</a>
    </td>
  </tr>
</table>

<sub>Verified on 2026-12-16: <a href="https://github.com/pulls?q=is%3Apr+author%3Apei711+is%3Amerged+-user%3Apei711">94 merged external PRs</a> across open-source projects, also including <a href="https://github.com/CopilotKit/CopilotKit/pulls?q=is%3Apr+author%3Apei711+is%3Amerged">CopilotKit</a> (3 PRs), <a href="https://github.com/vercel/ai/pull/24407">Vercel AI SDK</a>, <a href="https://github.com/PrefectHQ/fastmcp/pull/5570">FastMCP</a>, and <a href="https://github.com/agentscope-ai/agentscope/pull/3504">AgentScope</a>.</sub>

## What I work on

- **AI Agent Harness & Runtime** — multi-session `asyncio` scheduling, Git Worktree workspace isolation, SRT Sandbox least-privilege execution, Savepoint auto-rollback, failure memory, and Checkpoint/Resume.
- **Context, MCP & Evaluation** — layered context compression, Prompt Cache prefix protection, MCP capability discovery and pagination, SSE streaming reliability, trajectory replay, and SWE-bench / LLM-as-a-Judge evaluation.
- **High-Concurrency Java Backend** — Spring Boot service design, Redis Lua sharded inventory control, MySQL MVCC/locking and FEFO composite indexing, and Caffeine + Redis two-level cache consistency.
- **Distributed Reliability & Governance** — Transactional Outbox + Kafka reliable delivery, idempotent consumers, dead-letter retries, token-bucket rate limiting, bounded-pool slow-call isolation, fallback degradation, and reconciliation.
- **Open-Source Engineering** — root-cause runtime and protocol fixes, deterministic regression tests, and reproducible verification across active AI Agent frameworks.

## GitHub snapshot

<div align="center">
  <a href="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-light-mode-only" target="_blank">
    <img src="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-light-mode-only" alt="Junpei Zhang's GitHub statistics" height="185" />
  </a>
  <a href="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-light-mode-only">
    <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-light-mode-only" alt="Languages by code size in Junpei Zhang's public, non-forked repositories" height="185" />
  </a>
</div>

<div align="center">
  <a href="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&theme=calm&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-dark-mode-only" target="_blank">
    <img src="https://github-readme-stats-one-bice.vercel.app/api?username=pei711&theme=calm&show_icons=true&include_all_commits=true&hide=contribs&v=20261216#gh-dark-mode-only" alt="Junpei Zhang's GitHub statistics" height="185" />
  </a>
  <a href="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&theme=calm&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-dark-mode-only">
    <img src="https://github-readme-stats-one-bice.vercel.app/api/top-langs/?username=pei711&theme=calm&layout=compact&langs_count=8&custom_title=Languages%20in%20my%20repos&v=20261216#gh-dark-mode-only" alt="Languages by code size in Junpei Zhang's public, non-forked repositories" height="185" />
  </a>
</div>

<div align="center">
  <sub>Stats-card snapshot verified on 2026-12-16: 98 stars · 503 commits · 436 pull requests · 6 issues.</sub>
  <br />
  <sub>Language percentages reflect public, non-forked repositories (Python Agent runtime + Java/TypeScript full-stack backend).</sub>
</div>

## Core stack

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
  <sub>Open to AI Agent Engineering &amp; Java Backend internships (available within 1 week · 5 days/week · 6+ months). Always happy to collaborate on agent runtimes, backend systems, and open source.</sub>
</div>
