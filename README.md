### rfioly

I build execution runtimes, evaluation tools, and bridges for LLM agents.

**[contextd](https://github.com/rfioly/contextd)** — diagnosable hybrid retrieval and context packing engine (PostgreSQL `pgvector` HNSW + native `tsvector`/GIN, RRF-CE fusion, ContextPacker with explicit drop reasons, 4-layer deterministic error attribution, thin stdio MCP server, and Vue 3 waterfall console). Measured `Recall@10 0.6286→0.8571` (`MRR 0.2829→0.3353`) on blind FastAPI queries with `text-embedding-v4` + `qwen3-rerank`, `94.70–112.91 QPS` at 204 chunks (`72.02–75.00 QPS` at 5,000 chunks, 0% errors), and `6.33 QPS` (`P50 706.88 ms`) on live Bailian API.

**[agentd](https://github.com/rfioly/agentd)** — multi-tenant AI agent execution platform (FastAPI, ARQ, PostgreSQL 16, Redis 7, Docker sandbox with ext4 project quotas, Prometheus/Grafana, Vue 3 SSE console). Supports OpenAI-compatible models, fencing-token crash recovery, SSRF-guarded tools, optional `contextd` `knowledge_search` integration, and direct export to `trace2eval`. Measured 88.3 req/s submit, 8.37 task/s end-to-end with container isolation, 264 ms median container run.

**[trace2eval](https://github.com/rfioly/trace2eval)** — turn production LLM traces into a deterministic regression test set (`pip install trace2eval-cli`), so a prompt change that fixes one case does not quietly break eleven others. Zero third-party dependencies.

**[ue5-editor-agent](https://github.com/rfioly/ue5-editor-agent)** — drive the Unreal Engine 5 editor from an LLM agent over its built-in Python Remote Execution channel (`pip install ue5-editor-agent`). No C++ plugin, no project changes. 31 tools, 151 tests, zero third-party dependencies. It can take a screenshot of what it just changed, so the loop closes on evidence instead of on the model's own claim.

**[ue-remote-exec](https://github.com/rfioly/ue-remote-exec)** — that project's transport layer, extracted. Find a running editor over multicast, let it connect back over TCP, run Python in it. Zero dependencies.

**[chat-ledger](https://github.com/rfioly/chat-ledger)** — a chat-style bookkeeping PWA with no server, no account, and no review queue.

---

Three things I keep running into, in case they save you an afternoon:

- **Unreal's Python Remote Execution connects backwards.** You do not connect to the editor; you listen, send an `open_connection` over UDP, and the editor dials *you*. Any client that calls `socket.connect()` will hang forever.
- **`MulticastBindAddress` is one value used as three** — bind address, join interface, and egress interface — and it defaults to `127.0.0.1` in 5.8. The TTL defaults to `0`, which per the engine's own comment means *local host only*. So "remote" execution is machine-local on two independent settings out of the box.
- **The same bind address filters group delivery on Linux and not on Windows.** Bind `127.0.0.1`, join `239.0.0.1`: Windows delivers the packet, Linux drops it silently, with the socket still listed as listening.

All of them are written up with source line numbers in [ue-remote-exec's docs](https://github.com/rfioly/ue-remote-exec/blob/main/docs/remote-execution-traps.md).