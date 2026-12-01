### rfioly

I build tools that let a program drive a GUI it was never given an API for.

**[ue5-editor-agent](https://github.com/rfioly/ue5-editor-agent)** — drive the Unreal Engine 5 editor from an LLM agent over its built-in Python Remote Execution channel. No C++ plugin, no project changes. 31 tools, 151 tests, zero third-party dependencies. It can take a screenshot of what it just changed, so the loop closes on evidence instead of on the model's own claim.

**[ue-remote-exec](https://github.com/rfioly/ue-remote-exec)** — that project's transport layer, extracted. Find a running editor over multicast, let it connect back over TCP, run Python in it. Zero dependencies.

**[trace2eval](https://github.com/rfioly/trace2eval)** — turn production LLM traces into a regression test set, so a prompt change that fixes one case does not quietly break eleven others.

**[chat-ledger](https://github.com/rfioly/chat-ledger)** — a chat-style bookkeeping PWA with no server, no account, and no review queue.

---

Three things I keep running into, in case they save you an afternoon:

- **Unreal's Python Remote Execution connects backwards.** You do not connect to the editor; you listen, send an `open_connection` over UDP, and the editor dials *you*. Any client that calls `socket.connect()` will hang forever.
- **`MulticastBindAddress` is one value used as three** — bind address, join interface, and egress interface — and it defaults to `127.0.0.1` in 5.8. The TTL defaults to `0`, which per the engine's own comment means *local host only*. So "remote" execution is machine-local on two independent settings out of the box.
- **The same bind address filters group delivery on Linux and not on Windows.** Bind `127.0.0.1`, join `239.0.0.1`: Windows delivers the packet, Linux drops it silently, with the socket still listed as listening.

All of them are written up with source line numbers in [ue-remote-exec's docs](https://github.com/rfioly/ue-remote-exec/blob/main/docs/remote-execution-traps.md).
