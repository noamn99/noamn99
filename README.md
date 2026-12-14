## Hi, I'm Noam

I build tools to test how AI agents interact with software. I study management and economics and also work on web accessibility and electronic invoicing.

### [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab)

**What happens to `"007"` on the way to an MCP tool?**

I built a local server that records what each client sends. I gave four command-line clients the same JSON input, `{"v":"007"}`. The tool accepts strings and integers, so `7` is valid even though the leading zeros are gone.

| Client | What the server received |
| --- | --- |
| [FastMCP TypeScript 1.18.2](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-ts-1_18_2-json-string-unions-integer-text-first) | `{"v":7}` |
| [FastMCP Python 4.2.9](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [mcporter 0.18.0](https://noamn99.github.io/agent-reliability-lab/#r-mcporter-0_18_0-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [MCP Inspector 2.19.0](https://noamn99.github.io/agent-reliability-lab/#r-inspector-2_19_0-json-string-unions-integer-text-first) | `{"v":"007"}` |

[Explore the full report](https://noamn99.github.io/agent-reliability-lab/) · [Check your schema offline](https://github.com/noamn99/agent-reliability-lab#try-it-offline) · [Read the bug report](https://github.com/PrefectHQ/fastmcp/issues/7386)

The [14 Dec 2026 snapshot](https://github.com/noamn99/agent-reliability-lab/blob/64bfcd8293ecd3d524874d2f8dcafeb63ae80b6e/README.md#matrix-results) covers 99 test cases across 11 client versions (1,089 results).

### Open source

- [Microsoft TypeChat #564](https://github.com/microsoft/TypeChat/pull/564) — I proposed a fix for a startup failure when a Python dataclass computes a field in `__post_init__`.
- [mcporter #554](https://github.com/openclaw/mcporter/pull/554) — I submitted a fix for a CLI bug that could send `blue` after the user changed a tool argument to `red`.
- [FastMCP #7378](https://github.com/PrefectHQ/fastmcp/issues/7378) — I reported a mismatch between equivalent schemas and [found a regression in the proposed fix](https://github.com/PrefectHQ/fastmcp/pull/7387#issuecomment-7716198853).
- [FastMCP security advisory](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg) — FastMCP credited me as one of the independent reporters of an identity isolation issue fixed in 4.2.9.
