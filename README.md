<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Kunta Mallik Raj, backend engineer at eSentire. I build real-time, event-driven backends." src="assets/banner-light.svg" width="100%">
</picture>

<p>
  <a href="https://www.linkedin.com/in/kuntamallikraj/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0e171c?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:kuntamallikraj@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-0e171c?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://distributedsystemsbymallik.hashnode.dev"><img alt="Blog" src="https://img.shields.io/badge/Blog-0e171c?style=flat-square&logo=hashnode&logoColor=white"></a>
  <a href="https://leetcode.com/u/mallik_1503/"><img alt="LeetCode Knight" src="https://img.shields.io/badge/LeetCode_Knight-0e171c?style=flat-square&logo=leetcode&logoColor=white"></a>
  <a href="https://marketplace.visualstudio.com/items?itemName=kuntamallikraj.devdeck-start-page"><img alt="VS Code Marketplace" src="https://img.shields.io/badge/VS_Code_Marketplace-0e171c?style=flat-square&logo=visualstudiocode&logoColor=white"></a>
</p>

### Right now

I own the real-time CDC and WebSocket infrastructure behind a multi-tenant SOC platform at **eSentire**. Every write to a finding becomes a change event (Postgres triggers + Snowflake), fans out through **Amazon SNS**, and reaches analysts and customers over a **WebSocket service** with Redis locks, presence, rate limits and tenant isolation.

<table>
  <tr>
    <td align="center" width="25%"><h2>4.5M+</h2>events a month</td>
    <td align="center" width="25%"><h2>2,000+</h2>tenants</td>
    <td align="center" width="25%"><h2>15 → 5 min</h2>critical-finding response</td>
    <td align="center" width="25%"><h2>~200 ms</h2>edit to screen</td>
  </tr>
</table>

### Products I founded

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://emptycampus.com"><img src="assets/emptycampus.jpg" alt="eMpTy campus home page"></a>
      <h4><a href="https://emptycampus.com">eMpTy campus</a></h4>
      School-management SaaS. Live in <b>5 schools</b>, used by <b>3,000+ parents</b> and <b>350+ faculty</b>.
      <br><sub>React · FastAPI · PostgreSQL · Oracle Cloud</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://heydsa.com"><img src="assets/heydsa.jpg" alt="HeyDSA home page"></a>
      <h4><a href="https://heydsa.com">HeyDSA</a></h4>
      Interview-prep platform, built and run solo. <b>1K+ users</b>, <b>15K+ page views</b>, <b>569+ problems</b>.
      <br><sub>React · FastAPI · Socket.IO · Redis</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://createhq.netlify.app/"><img src="assets/creatorhq.jpg" alt="CreatorHQ home page"></a>
      <h4><a href="https://createhq.netlify.app/">CreatorHQ</a></h4>
      An operating system for Instagram creators: brand deals, analytics, rate cards and media kits in one place.
      <br><sub>Next.js · FastAPI · Supabase</sub>
    </td>
  </tr>
</table>

### Developer tools

<table>
  <tr>
    <td width="55%" valign="top">
      <a href="https://marketplace.visualstudio.com/items?itemName=kuntamallikraj.devdeck-start-page"><img src="assets/devdeck.gif" alt="DevDeck demo: pick a category, open its projects, then see your progress"></a>
    </td>
    <td width="45%" valign="top">
      <h4><a href="https://marketplace.visualstudio.com/items?itemName=kuntamallikraj.devdeck-start-page">DevDeck</a>, VS Code extension</h4>
      Replaces VS Code's blank window with a start page for your projects, and keeps a private record of your progress: time, files changed, streaks and an activity heatmap.
      <br><br>
      <code>ext install kuntamallikraj.devdeck-start-page</code>
    </td>
  </tr>
</table>

| Python package | What it does |
|---|---|
| [kasper-cache](https://pypi.org/project/kasper-cache/) | Pluggable cache adapter: Redis, in-memory or Memcached behind one interface |
| [kasper-socket](https://pypi.org/project/kasper-socket/) | Async WebSocket helper for connections, rooms, broadcast and presence |
| [kasper-idempotent](https://pypi.org/project/kasper-idempotent/) | Redis-backed idempotency-key decorator for exactly-once event handlers |

### Open source

- **[grimmory-tools/grimmory](https://github.com/grimmory-tools/grimmory/pull/1581)**: convert AuthorMatchComponent state to signals (merged)
- **[mxm-mrz/backend_failure_lab](https://github.com/mxm-mrz/backend_failure_lab/pull/3)**: Mermaid diagrams for the N+1 queries case study (merged)
- **[ReginaldErzoah/Aniwa](https://github.com/ReginaldErzoah/Aniwa/pull/59)**: docstrings for the dataset reader (merged)
- **[carlos-emr/carlos](https://github.com/carlos-emr/carlos/pull/2414)**: enable the WAF rate-limit filter by default (open)

### Stack

<img src="https://skillicons.dev/icons?i=py,cpp,java,ts,fastapi,flask,redis,postgres,mysql,aws,docker,terraform,grafana,react,nginx&perline=15" alt="Python, C++, Java, TypeScript, FastAPI, Flask, Redis, PostgreSQL, MySQL, AWS, Docker, Terraform, Grafana, React, Nginx">

Plus Snowflake, Helm, Socket.IO and LangChain. Day to day I think in distributed systems, CDC, event-driven architecture, concurrency control, multi-tenancy and rate limiting.

### Beyond code

- I write about distributed systems at **[distributedsystemsbymallik.hashnode.dev](https://distributedsystemsbymallik.hashnode.dev)**
- 2 published research papers (IEEE, Atlantis Press)
- LeetCode Knight (1864), 1,000+ problems solved; GeeksforGeeks Institute Rank #1
- B.Tech in IT, Vignan Institute of Technology and Science (2025), Department Topper; invited back as an alumni guest lecturer

<sub>Open to backend and distributed-systems roles. The fastest way to reach me is [kuntamallikraj@gmail.com](mailto:kuntamallikraj@gmail.com).</sub>
