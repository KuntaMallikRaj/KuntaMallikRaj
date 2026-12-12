## Hi, I'm Kunta Mallik Raj

**Backend software engineer at [eSentire](https://www.esentire.com).** I build real-time, event-driven systems, and the products that run on them.

At eSentire I own the real-time CDC and WebSocket infrastructure behind a multi-tenant SOC platform used by **2,000+ tenants**: Postgres triggers and Snowflake feed change events through Amazon SNS into a WebSocket service, so analysts and customers see each other's edits in about 200 ms.

- **4.5M+ events a month** through the CDC pipeline I designed
- **15 → 5 min** response time on critical findings, after re-architecting real-time alerting across 3 microservices
- **45 s → 10 s** finding create/update latency, from async notification fan-out

### What I'm building

| Project | What it is |
|---|---|
| **[eMpTy campus](https://emptycampus.com)** | School-management SaaS, live in 5 schools with 3,000+ parents and 350+ faculty |
| **[HeyDSA](https://heydsa.com)** | Interview-prep platform with 1K+ users and 569+ problems |
| **[DevDeck](https://marketplace.visualstudio.com/items?itemName=kuntamallikraj.devdeck-start-page)** | VS Code extension: a start page for your projects, with progress tracking. `ext install kuntamallikraj.devdeck-start-page` |
| **[kasper-cache](https://pypi.org/project/kasper-cache/)** | Pluggable cache adapter: Redis, in-memory or Memcached behind one interface |
| **[kasper-socket](https://pypi.org/project/kasper-socket/)** | Async WebSocket helper for connections, rooms, broadcast and presence |
| **[kasper-idempotent](https://pypi.org/project/kasper-idempotent/)** | Redis-backed idempotency-key decorator for exactly-once event handlers |

### Open source

- [grimmory-tools/grimmory](https://github.com/grimmory-tools/grimmory/pull/1581): convert AuthorMatchComponent state to signals (merged)
- [mxm-mrz/backend_failure_lab](https://github.com/mxm-mrz/backend_failure_lab/pull/3): Mermaid diagrams for the N+1 queries case study (merged)
- [ReginaldErzoah/Aniwa](https://github.com/ReginaldErzoah/Aniwa/pull/59): docstrings for the dataset reader (merged)
- [carlos-emr/carlos](https://github.com/carlos-emr/carlos/pull/2414): enable the WAF rate-limit filter by default (open)

### Stack

- **Languages:** Python, SQL, C++, Java, TypeScript
- **Backend:** FastAPI, Flask, WebSockets, Socket.IO, Redis, PostgreSQL, MySQL, LangChain
- **Cloud and infra:** AWS (SNS, SQS, IAM, API Gateway), Snowflake, Oracle Cloud, Terraform, Helm, Docker, Grafana
- **Concepts:** distributed systems, CDC, event-driven architecture, concurrency control, multi-tenancy, rate limiting

### Also

- I write about distributed systems at [distributedsystemsbymallik.hashnode.dev](https://distributedsystemsbymallik.hashnode.dev)
- 2 published research papers (IEEE, Atlantis Press)
- LeetCode Knight (1864), 1,000+ problems solved; GeeksforGeeks Institute Rank #1
- B.Tech in IT, Vignan Institute of Technology and Science, 2025, Department Topper

### Get in touch

[kuntamallikraj@gmail.com](mailto:kuntamallikraj@gmail.com) · [LinkedIn](https://www.linkedin.com/in/kuntamallikraj/) · [LeetCode](https://leetcode.com/u/mallik_1503/) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/kuntamallikraj)
