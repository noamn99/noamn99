## Hi, I'm Noam

I build tools to test how AI agents interact with software. I study management and economics and also work on web accessibility and electronic invoicing.

### [Agent Reliability Lab](https://github.com/noamn99/agent-reliability-lab)

[**Check an MCP schema in your browser**](https://noamn99.github.io/agent-reliability-lab/check.html) · [Explore the report](https://noamn99.github.io/agent-reliability-lab/) · [Run locally](https://github.com/noamn99/agent-reliability-lab#try-it-offline)

**What happens to `"007"` on the way to an MCP tool?**

I sent `{"v":"007"}` through four command-line clients to a local server that records each call. The tool accepts strings and integers. If a client drops the leading zeros, the new value still passes validation.

| Client | What the server received |
| --- | --- |
| [FastMCP TypeScript 1.19.0](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-ts-1_19_0-json-string-unions-integer-text-first) | `{"v":7}` |
| [FastMCP Python 4.2.9](https://noamn99.github.io/agent-reliability-lab/#r-fastmcp-4_2_9-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [mcporter 0.18.0](https://noamn99.github.io/agent-reliability-lab/#r-mcporter-0_18_0-json-string-unions-integer-text-first) | `{"v":"007"}` |
| [MCP Inspector 2.19.0](https://noamn99.github.io/agent-reliability-lab/#r-inspector-2_19_0-json-string-unions-integer-text-first) | `{"v":"007"}` |

I [reported this behavior](https://github.com/PrefectHQ/fastmcp/issues/7386) and [proposed a fix](https://github.com/PrefectHQ/fastmcp/pull/7422). In a [local comparison of two source builds](https://github.com/noamn99/agent-reliability-lab/blob/main/validation/fastmcp-ts-7422.md), **93 of 99 calls** matched the expected arguments with the patch, up from 79. All 79 previous matches held.

[See an agent-browser example](https://noamn99.github.io/agent-reliability-lab/agent-browser-headers.html) · [Pablo-aps tested the workaround in Chrome](https://github.com/vercel-labs/agent-browser/discussions/2990#discussioncomment-20426809) · [1,188 results across 12 released client versions](https://github.com/noamn99/agent-reliability-lab/blob/a58700b2f54a676f48a6a5f712cfdf302a1474fd/README.md#matrix-results)

### Proposed fixes

- [Pydantic Settings #1231](https://github.com/pydantic/pydantic-settings/pull/1231) — I proposed a fix for a command-line round trip that can silently select a different enum member.
- [Microsoft TypeChat #564](https://github.com/microsoft/TypeChat/pull/564) — I proposed a fix for a startup failure when a Python dataclass computes a field in `__post_init__`.
- [mcporter #554](https://github.com/openclaw/mcporter/pull/554) — I submitted a fix for a CLI bug that could send `blue` after the user changed a tool argument to `red`.

### Bug reports and reviews

- [OpenAI Python SDK](https://github.com/openai/openai-python/issues/4415) — I reported that setting `max_concurrency=0` stalls async file uploads before the first request. [Another contributor reproduced it on asyncio and Trio](https://github.com/openai/openai-python/issues/4415#issuecomment-7725517585).
- [Hugging Face Datasets](https://github.com/huggingface/datasets/issues/9356) — I showed how a round trip through pandas can turn a missing tool argument into an explicit null. I also [caught double encoding in a proposed fix](https://github.com/huggingface/datasets/pull/9357#discussion_r4926896738).
- [FastMCP Python](https://github.com/PrefectHQ/fastmcp/issues/7378) — I reported a mismatch between equivalent schemas and [found a regression in the proposed fix](https://github.com/PrefectHQ/fastmcp/pull/7387#issuecomment-7716198853). [The author added tests for both branch orders](https://github.com/PrefectHQ/fastmcp/pull/7387#issuecomment-7722422911).
- [FastMCP security advisory](https://github.com/PrefectHQ/fastmcp/security/advisories/GHSA-4wv4-fj64-gpmg) — FastMCP credited me as one of the independent reporters of an identity isolation issue fixed in 4.2.9.
