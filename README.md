# PPQ AI API Guide: How to Connect Claude Code, Cursor, and OpenWebUI, What Each Request Costs, and When Private Mode Is Worth It (OpenAI-Compatible Setup With the One /v1 Gotcha)

The PPQ AI API is OpenAI compatible. Point your existing OpenAI SDK or tool at `https://api.ppq.ai/v1`, swap in a PPQ key, and most things just work, including with non-OpenAI models. There are no subscription tiers: PPQ (PayPerQ) bills pay-per-prompt, per token, and the exact cost of every request is logged in your account. If you want to check prices before wiring anything up, the live model catalog lists current per-token rates for every model.

> **Quick take:** PPQ fits developers and heavy AI-tool users who want one OpenAI-compatible endpoint for many models without a monthly plan. Billing is per request, in USD, with no setup fee. 👉 [Create your PPQ API key and start pay-per-prompt](https://ppq.ai/invite/febae3ed)

Since PPQ has no plan tiers, here's the reference table that actually matters for this keyword: what to plug in where, and what it costs.

| What you're doing | What to use | Worth knowing |
| --- | --- | --- |
| Calling the API from your own code | `POST https://api.ppq.ai/v1/chat/completions` | The path without `/v1` (`https://api.ppq.ai/chat/completions`) also works |
| Configuring a third-party tool | Base URL `https://api.ppq.ai/v1` | If the tool adds `/v1` itself, enter `https://api.ppq.ai` instead |
| Checking a model's price | Model catalog at `api.ppq.ai/v1/models` | Look at `pricing.input_per_1M_tokens` and `pricing.output_per_1M_tokens`, in USD |
| Checking what you actually spent | Query history and Account activity on ppq.ai | Every request's cost is listed individually |
| Handling an empty balance | The API returns `402 Payment Required` | Top up and resend; nothing was silently charged |
| Feeding an AI agent the docs | [ppq.ai/llms.txt](https://ppq.ai/llms.txt) | Machine-readable, built for coding assistants and agents |

## Your first request

PPQ's own docs use the standard OpenAI Python SDK with one changed line, the base URL:

python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.ppq.ai/v1",
    api_key="YOUR_API_KEY",
)

response = client.chat.completions.create(
    model="claude-sonnet-5.5",
    messages=[{"role": "user", "content": "Hello, how are you?"}],
)

print(response.choices[0].message.content)


`claude-sonnet-5.5` is the example model from PPQ's documentation. To run something else, replace it with an ID from the [AI models page](https://ppq.ai/api-docs/chat-models). Standard OpenAI Chat Completions parameters are accepted, though each model supports a different subset; the `supported_parameters` field in the models endpoint tells you what a given model allows.

## Plugging PPQ into third-party tools

This is where the base URL detail trips people up. PPQ maintains official setup tutorials for Claude Desktop, Claude Code, Cline, Aider, OpenClaw, Roo, OpenWebUI, RxResume, Hermes, Kilo Code, JanitorAI, Shakespeare, OpenCode, Cursor, and Goose, with more on their blog. The rule from the docs: set `https://api.ppq.ai/v1` as the base URL, unless the tool appends `/v1` on its own, in which case you enter `https://api.ppq.ai` and let it add the rest. Getting this wrong usually shows up as a 404 on the model list rather than an auth error, so it's the first thing to check.

Claude Code deserves its own paragraph because its credential handling is unusually picky. PPQ's guide points it at `https://api.ppq.ai` as `ANTHROPIC_BASE_URL` with your PPQ key in `ANTHROPIC_AUTH_TOKEN`. Two things the guide calls out that most tutorials skip:

- **`settings.json` beats your shell.** If `~/.claude/settings.json` has an `env` block with these variables, that value applies even when you export a different one in your shell. A stale token left in settings is the one that gets sent. Run `/status` to see which source is active.
- **A rejected key retries for about four minutes.** Claude Code shows `401 API key not found or has been revoked` and retries up to 10 times before asking you to `/login`. Re-copy the key from ppq.ai/api-docs, clear any saved Anthropic login with `/logout`, and if the login prompt still appears, enable the `claudeCode.disableLoginPrompt` VS Code setting.

PPQ also publishes a machine-readable doc at [ppq.ai/llms.txt](https://ppq.ai/llms.txt), so if your workflow is "tell the agent to figure it out," you can hand it that file directly. 👉 [Open PPQ's integration tutorials for your specific tool](https://ppq.ai/invite/febae3ed)

## What each request actually costs

Every model prices separately, per token, in USD. The catalog at `api.ppq.ai/v1/models` carries `pricing` fields per model, so there's no guessing. For a concrete sense of scale, PPQ's own Claude Code guide cites `qwen/qwen3.7-flash` at $0.03165 per 1M input tokens and $0.13715 per 1M output tokens at the time of writing; treat the catalog as the source of truth for current rates, since these change.

Two billing behaviors worth knowing before you build on it:

- The cost of each individual request is listed in Query history and on Account activity, so you can reconcile a bill down to the call.
- An insufficient balance returns `402 Payment Required` rather than charging partially or queueing. If your production code hits a 402 mid-stream, that's the wallet, not the model.

There's no minimum subscription to cancel and no recurring charge to forget about, which is the honest trade-off: predictable monthly cost is exactly what you give up. If you run a large, steady workload and prefer a flat rate, a provider with subscription plans may suit you better; if your usage is spiky or you're evaluating many models, per-request billing usually comes out cheaper.

## Parameters PPQ adds on top of OpenAI

A few options exist that you won't find in OpenAI's own docs, and in the OpenAI Python SDK you pass them via `extra_body`:

- `provider`: picks the upstream provider serving the model, including Zero Data Retention with `{"zdr": true}`, meaning the provider keeps no logs of the request. Details in PPQ's routing preferences docs.
- `plugins`: `[{"id": "web"}]` makes the model search the web before answering, on any chat model. There's also a `web_search` tool variant that lets the model decide when to search.
- `pii_redaction`: `true` replaces personal data with placeholders before the request reaches the provider, then restores it in the reply. For anything touching customer data, this is the option to look at first.

Routing is controlled without a separate endpoint: `model` takes an ID or alias, optionally with a suffix such as `:floor` to bias toward price or reliability across the upstream providers behind the same model. One subtlety on reasoning: pass `reasoning`, for example `{"effort": "high"}`, and use it *instead of* a `:thinking` suffix on models without a reasoning variant, such as Claude.

If you parse SSE streams yourself, note that PPQ streams can contain lines starting with `:`. Those are keep-alive comments, not malformed data; skip them in your parser. 👉 [See PPQ's current billing model and per-model rates](https://ppq.ai/invite/febae3ed)

## Private mode: a local proxy for TEE models

PPQ's differentiating feature is private mode. You set your `PPQ_API_KEY` environment variable and run `npx ppq-private-mode` (Node.js 20 or later). It starts a local proxy on `http://127.0.0.1:8787`, verifies a hardware attestation, and supports `GET /v1/models`, `POST /v1/chat/completions` (OpenAI style), and `POST /v1/messages` (Anthropic style). Configuration from there:

- **OpenAI SDK:** base URL `http://127.0.0.1:8787/v1`
- **Claude Code:** base URL `http://127.0.0.1:8787` (again, no `/v1`), with the same settings.json caveat about credential sources

Private models have their own IDs in the catalog, prefixed with `private/`, such as `private/glm-5-3` and `private/deepseek-v4-1-flash`. They run inside secure hardware enclaves with client-side encryption, and the proxy prints the attestation result on startup, so you can see the enclave and code fingerprint it verified. Several of them, including the two just named plus `gpt-oss-120b`, `llama3-3-70b`, and `kimi-k3-1-pro`, support tool calls. PPQ's full walkthrough lives at its Claude Code guide on the blog.

## Who PPQ is for, and the decision rule

PPQ makes sense when one of these describes you: you're already using OpenAI-compatible tools and want to switch models without rewriting code; you use several models across different tools and don't want a separate subscription for each; or you handle sensitive prompts and want the ZDR, PII redaction, or full private-TEE path. It's a weaker fit if you need a fixed monthly cost for a very large, constant workload, or if you exclusively use one provider's first-party tooling anyway, since going direct to that provider avoids the middleman.

Before you commit, check two things: the current per-token rate for the specific models you'll actually run (in the catalog, not a blog post), and whether your main tool is on PPQ's tutorial list, which tells you the integration path is documented rather than improvised.

If that matches what you need, here's where to start: 👉 [Set up the PPQ AI API with your own key](https://ppq.ai/invite/febae3ed)
