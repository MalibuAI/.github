<p align="center">
  <a href="https://malibu.tech">
    <img src="https://raw.githubusercontent.com/MalibuAI/.github/main/assets/malibu-sunset-official.png" alt="Malibu" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://malibu.tech/console/keys/">Get Free API Key (1M tokens/day)</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/models/">52+ Models &amp; Pricing</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/plans/">Malibu Plans</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/verify/">TEE Verification</a> &nbsp;·&nbsp;
  <a href="https://malibu.tech/host/">Host Your GPU or Mac</a> &nbsp;·&nbsp;
  <a href="https://x.com/malibuonbase">@malibuonbase</a>
</p>

Malibu is an OpenAI- and Anthropic-compatible AI inference router serving 52+ uncensored and frontier models from one endpoint (`https://api.malibu.tech/v1`), with hardware-attested Intel TDX and NVIDIA Confidential Compute TEEs, non-expiring credits, and 1M free tokens/day with no card required.

## Quickstart

Point any OpenAI SDK, Anthropic SDK, Claude Code, Codex CLI, Cline, Roo Code, or Cursor client at `https://api.malibu.tech/v1` with a free key from [malibu.tech/console/keys](https://malibu.tech/console/keys/):

```bash
curl https://api.malibu.tech/v1/chat/completions \
  -H "Authorization: Bearer $MALIBU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek/deepseek-v4.1-flash-uncensored",
    "messages": [{"role": "user", "content": "Hello from Malibu"}]
  }'
```

For Anthropic-native tools (such as Claude Code), set `ANTHROPIC_BASE_URL=https://api.malibu.tech` and `ANTHROPIC_API_KEY=$MALIBU_API_KEY`.

Machine-readable docs for agents: [`llms.txt`](https://malibu.tech/llms.txt) · [`skill.md`](https://get.malibu.tech/skill.md) · [`/v1/rate-card`](https://api.malibu.tech/v1/rate-card)

## Pricing and Benchmarks

| Model | Malibu PAYG (per 1M) | Malibu Builder Plan ($19) | Reference / Proof |
|---|---|---|---|
| `deepseek/deepseek-v4.1-flash` | `$0.020 / $0.120` | **`$0.014 / $0.105`** | 95% off DeepSeek `$0.30 / $1.20` peak API, 24/7 flat |
| `deepseek/deepseek-v4.1-flash-uncensored` | `$0.120 / $0.480` | Wholesale tier | #4 of 51 on [BasedBench](https://basedbench.pdl.wtf) (89% based, `$0.18` full run, 0 errors) |
| `zai-org/glm-5.3-flash-uncensored` | **1M free/day** (`$0.096 / $0.32` overflow) | Included | #8 on BasedBench (85% based) |
| `moonshotai/kimi-k3.1-pro-uncensored` | `$0.40 / $1.60` | Wholesale tier | 85% on BasedBench vs 37% stock |
| `claude-sonnet-5-5` / `gpt-6.2-astra` | Up to 40-50% off list | Universal credits | Full 52+ catalog at [malibu.tech/models](https://malibu.tech/models/) |

On Malibu Plans (`Starter Plan` `$9`, `Builder Plan` `$19`, `Pro Plan`, `Max Plan`), 100% of your Base USDC deposit stays in your account as non-expiring universal credits across all 52+ models while unlocking 30-day wholesale rates.

## Repositories

- **[MalibuAI/malibu-core](https://github.com/MalibuAI/malibu-core):** Open-source gateway, coordinator, TEE attestation, and inference router.
- **[MalibuAI/malibu-apple](https://github.com/MalibuAI/malibu-apple):** Native macOS app (`Malibu.app`) for local Apple Silicon inference and community hosting.
- **[MalibuAI/malibu](https://github.com/MalibuAI/malibu):** Web console, model catalog, TEE verification center, and documentation ([malibu.tech](https://malibu.tech)).

## Earn With Malibu

- **Host compute:** Connect an Apple Silicon Mac or NVIDIA GPU via [malibu.tech/host](https://malibu.tech/host/).
- **Affiliate program:** Earn up to 20% lifetime commission in Base USDC on referred API spend at [malibu.tech/affiliate](https://malibu.tech/affiliate/).
