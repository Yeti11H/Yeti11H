<div align="center">

<!-- Animated Wave Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:1d4ed8,100:0ea5e9&height=200&section=header&text=Hi%2C%20I'm%20ooohyg%20%F0%9F%91%8B&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Java%20Backend%20%7C%20AI%20Agent%20%7C%20Apache%20ShenYu%20Contributor&descAlignY=58&descSize=18" width="100%" />

<!-- Animated Typing Tagline -->
<a href="https://github.com/Yeti11H">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&pause=1200&color=38BDF8&center=true&vCenter=true&width=720&lines=2028+CS+%26+InfoSec+Undergrad+%40+HNUST;17+Merged+Apache+PRs+(13+in+apache%2Fshenyu);Focusing+on+Gateway+Hot+Paths+%26+AI+Proxy+Observability;Building+Reliable+Java+Agents+%26+Multi-level+Caches" alt="Typing SVG" />
</a>

<p>
  <img src="https://img.shields.io/badge/Apache%20ShenYu-13%20Merged%20PRs-2563eb?style=flat-square&logo=apache&logoColor=white" />
  <img src="https://img.shields.io/badge/Apache%20Ecosystem-17%20Merged%20PRs-0ea5e9?style=flat-square&logo=apache&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-17%20%2F%2021-f97316?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring%20WebFlux-Reactive-22c55e?style=flat-square&logo=spring&logoColor=white" />
</p>

</div>

---

### 🚀 Open-Source Highlights

Active contributor across the **Apache** ecosystem (**17 merged PRs**: `apache/shenyu` **13**, `shenyu-website` **2**, `shenyu-dashboard` **1**, `hertzbeat` **1**):

| Area | PR / Issue | Status | What I did |
| :--- | :--- | :---: | :--- |
| **AI Proxy Observability** | [`#9048`](https://github.com/apache/shenyu/pull/9048) · [`#9206`](https://github.com/apache/shenyu/pull/9206) · [`#9223`](https://github.com/apache/shenyu/pull/9223) | `Merged` | Completed the `#8125` budget observability series: effective request budgets (incl. `AiPassthroughExecutor.forwardNative`) and pre-admission remaining-budget snapshots, shipped as focused PRs with full tests, Checkstyle, RAT and IssueSpec checks. |
| **Master Build Rescue** | [`#9271`](https://github.com/apache/shenyu/pull/9271) | `Merged` | Diagnosed a merge-order regression between `#8809` and `#8496` in `AgentRequestContext` (`apiKeyId` → `attribution`); fixed `master` compilation in 2 lines and unblocked 10+ PRs. |
| **Gateway Hot-Path Indexing** | [`#9283`](https://github.com/apache/shenyu/issues/9283) · [`PR #9306`](https://github.com/apache/shenyu/pull/9306) | `In Review` | Responding to `#7650`: configuration-time tenant selector index (zero per-request state, atomic `volatile` snapshot, untrimmed request keys, config-order tie-breaking, opt-in default `false`, lazy `O(n)` build). JMH microbenchmark (500 tenants, `uri + X-Tenant`): **129.36 µs → 0.44 µs (292×)**, unknown tenant **782×**. |

---

### 🛠️ Selected Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yeti11H/ooohyg-agent">🤖 ooohyg-agent</a></h4>
      <p>Pluggable Java 21 Agent execution runtime supporting <code>ReAct</code>, <code>Plan-and-Execute</code>, and <code>Reflexion</code> strategies with explicit state-machine transitions and clean separation of technical vs. business failures.</p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/Yeti11H/ooohyg-cache">⚡ ooohyg-cache</a></h4>
      <p>Multi-level Java cache orchestration (<code>Caffeine</code> L1 + <code>Redis</code> L2 + L3 Loader) focusing on consistency under concurrency: invalidation bus, idempotent <code>eventId</code>, SingleFlight, Bloom filter, and TTL jitter.</p>
    </td>
  </tr>
</table>

---

### 🧠 Engineering Focus

- **Gateway & Concurrency**: matching hot paths, immutable atomic snapshots, low-allocation design, JMH benchmarking, mutation testing
- **AI Agent Systems**: tool calling, execution budgets & observability, recoverable workflows
- **Tech Stack**: Java 17/21 · Spring Boot / WebFlux · MySQL · Redis · Caffeine · Kafka · RocketMQ · Maven

---

### 📊 GitHub Activity
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Yeti11H/Yeti11H/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Yeti11H/Yeti11H/output/github-contribution-grid-snake.svg" />
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/Yeti11H/Yeti11H/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</div>

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Yeti11H&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=38bdf8&icon_color=0ea5e9&text_color=e2e8f0" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Yeti11H&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=38bdf8&text_color=e2e8f0" />
</div>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:1d4ed8,100:0f172a&height=100&section=footer" width="100%" />
</div>

---

📬 **Contact**: [zeleny66picek@hotmail.com](mailto:zeleny66picek@hotmail.com) · GitHub [@Yeti11H](https://github.com/Yeti11H)
