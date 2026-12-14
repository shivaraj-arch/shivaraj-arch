# Shivaraj M S

### AI systems engineer & security specialist · Founder, [Commonfolk Labs](https://commonfolklabs.com) · Bengaluru

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shivaraj-s313318231)
[![Website](https://img.shields.io/badge/commonfolklabs.com-Visit-ff5a5f?style=flat&logo=google-chrome&logoColor=white)](https://commonfolklabs.com)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=flat&logo=maildotru&logoColor=white)](mailto:admin@commonfolklabs.com)

I build AI products end to end, from the data pipeline and the model loop to the mobile app and the security review. I've worked for 15+ years across infrastructure, information security, data engineering and quantitative finance. I now run Commonfolk Labs, which builds tools that make everyday systems such as language, courts and markets work for the people they affect.

- Real-time AI: Gemini Live, LiveKit and WebRTC, with bidirectional voice translation in production on Android
- Agentic and grounded LLM pipelines: RAG, vector memory, eval harnesses, MCP
- Security: RLS and Postgres hardening, secret management, OAuth, threat modelling. PMP · ISC2 CC · RHCE
- Postgres and Supabase internals: Wasm foreign data wrappers, pg_cron, pg_net, Edge Functions

---

## What I'm building

| Project | What it is | Stack |
|---|---|---|
| **[Supabase Doctor](https://github.com/shivaraj-arch/supabase-doctor)** · [live](https://commonfolklabs.com/supabasedoctor/) | A read-only health, cost and security check-up for Supabase projects. It finds personal data exposed to the public key, anon-callable `SECURITY DEFINER` functions, wasted indexes and runaway cron jobs, and checks readiness for OAuth 2.1 / AI agents. Each finding comes with fix SQL. It connects through Supabase OAuth. | TypeScript, Postgres, Deno Edge Functions |
| **[cve-fdw](https://github.com/shivaraj-arch/cve-fdw)** · [v0.1.0](https://github.com/shivaraj-arch/cve-fdw/releases/tag/v0.1.0) | A foreign data wrapper for the NVD CVE API, so you can query live vulnerabilities in plain SQL from Postgres or Supabase. | Rust → WebAssembly, Supabase Wrappers |
| **[d̪ɐni](https://play.google.com/store/apps/details?id=com.dani.translator)** | Real-time call translation: each person speaks their own language and hears the other's, in both directions, live. | Gemini Live, LiveKit, React Native, Supabase |
| **[Karnataka High Court Transparency Monitor](https://karnataka-highcourt.commonfolklabs.com/)** · [scraper](https://github.com/shivaraj-arch/court-scraper) | Turns the court's daily cause list into a public dashboard comparing cases scheduled with cases heard. Every number comes from the parsed data; the LLM only writes prose about it. | Python, PostgreSQL, GitHub Actions, grounded RAG |
| **[Nifty Analytica](https://play.google.com/store/apps/details?id=com.niftyanalytica)** | NSE Nifty 50 options analytics: open interest, Black-Scholes vs market, implied volatility, institutional flows, and an agent that writes up the day. | React Native, Gemini, vector memory |
| **[claude-cache-watcher](https://github.com/shivaraj-arch/claude-cache-watcher)** | A VS Code status-bar monitor for Claude Code context fill, token cost and cache health. | JavaScript, VS Code API |
| **[AI Spark for LinkedIn](https://github.com/shivaraj-arch/linkedin-ai-wheel)** | A browser extension that explains any LinkedIn post in plain language and fact-checks it with source links, using an AI provider you choose: Gemini with Google Search grounding, OpenRouter, Groq, OpenAI, Anthropic and others. Read-only, and API keys stay local. | JavaScript, Chrome/Edge/Firefox extension APIs |
| **[webrtc-ICE](https://github.com/shivaraj-arch/webrtc-ICE)** | A minimal WebRTC signalling server and test page that exchanges SDP offers and answers and queues ICE candidates so two browsers can connect peer to peer. Built while prototyping the real-time calling for d̪ɐni. | Node.js, Express, WebRTC |

---

## Open source contributions

| Project | Pull request | What it does | Status |
|---|---|---|---|
| **supabase/phoenix** <br><sub>Supabase Realtime client</sub> | [#60](https://github.com/supabase/phoenix/pull/60) | Fixes an orphaned, still-open WebSocket when `disconnect()` runs while the socket is still connecting, as React Native on Android does. Binds open and close handlers to their own connection. Includes regression tests. Fixes [supabase-js#3053](https://github.com/supabase/supabase-js/issues/3053). | In review |
| **supabase/wrappers** | [#697](https://github.com/supabase/wrappers/pull/697) | Adds the CVE (NVD) Wasm wrapper to the community wrapper catalog | In review |
| **AXIOVEX/glossa-lab** <br><sub>Indus script research</sub> | [#804](https://github.com/AXIOVEX/glossa-lab/pull/804), [#919](https://github.com/AXIOVEX/glossa-lab/pull/919) | Source-checked archaic Kannada cognates against the Dravidian etymological dictionary. The check exposed mis-cited dictionary entries, which led the maintainers to audit and correct the whole repository. Credited in their v15 preprint. | Credited (v15) |
| **ktbyers/netmiko** <br><sub>Multi-vendor network SSH library</sub> | [#3258](https://github.com/ktbyers/netmiko/pull/3258) → [#3324](https://github.com/ktbyers/netmiko/pull/3324) | Fixed SSH login on Avaya/Extreme ERS switches, where the Ctrl-Y banner left a blank screen and timed out the prompt match. My commits shipped in the maintainer's PR #3324. | Merged (2023) |
| **bigchaindb/bigchaindb** | [#1434](https://github.com/bigchaindb/bigchaindb/pull/1434) → [#1512](https://github.com/bigchaindb/bigchaindb/pull/1512) | Added a connection timeout when creating a RethinkDB connection ([#1337](https://github.com/bigchaindb/bigchaindb/issues/1337)), with tests. My 8 commits shipped in #1512. | Merged (2017) |

---

## Toolbox

- **Languages:** Python · TypeScript / JavaScript · Rust · SQL · Bash · C/C++ · Java
- **AI:** Gemini (Live, agents) · RAG & evals · MCP · LangGraph · TensorFlow · scikit-learn
- **Data & backend:** PostgreSQL · Supabase · PySpark / Hadoop · REST
- **Mobile & real-time:** React Native · LiveKit · WebRTC
- **Infra & security:** GitHub Actions · Docker · Ansible · Jenkins · AWS · GCP · HashiCorp Vault · Zabbix
