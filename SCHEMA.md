# Schema

Several views of the same data, regenerated together and append-only.

## `daily/`
One pair of files per day, named by date (UTC): `daily/YYYY-MM-DD.txt` (plain IP list) and
`daily/YYYY-MM-DD.csv` (the first six columns of `indicators.csv`, without `evidence`,
which can be derived from `tags`). Each holds the IPs **first seen**
that day. Files are append-only: a past day never changes once written, so you can fetch a
date once and cache it. `manifest.json` lists the covered range (`first_day`, `last_day`).

## `ips.txt`
Plain text, one IPv4 per line. Lines starting with `#` are comments (header only). The
**curated** blocklist view — confirmed malicious, all-time, research scanners excluded.

## `active.txt`
Same as `ips.txt` but **aged**: only IPs whose `last_seen` is within the last 90 days
(`active_window_days` in `manifest.json`). The self-cleaning blocklist view.

## `feeds/all-observed.txt` / `.csv`
The **broad** tier: every IP the sensors flagged, *including* identified research scanners,
which carry the `research-scanner` tag. For hunting and enrichment — not a blocklist.

## `allowlist.txt`
The benign research-scanner ranges (Censys, Shadowserver, Palo Alto Xpanse, Shodan, …) we
exclude from the curated views, one CIDR per line with attribution. Published for
transparency; propose changes via a false-positive issue.

## `indicators.csv`
Header row, then one row per IP:

| Column | Type | Notes |
|---|---|---|
| `ip` | string | IPv4. |
| `category` | string | Primary category, e.g. `ssh-bruteforce`, `redis-exploit`, `ollama-abuse`, `canary-aws-key`, `payload-host`. |
| `confidence` | int | 0–100. 90 = direct decoy observation; 98 = planted-credential use. |
| `first_seen` | date | `YYYY-MM-DD` UTC, or empty. |
| `last_seen` | date | `YYYY-MM-DD` UTC, or empty. |
| `tags` | string | `|`-separated coarse labels. |
| `evidence` | string | `|`-separated `name:what-we-saw` codes, one or more per name on the IP; see [Evidence](#evidence). Empty when no name is attached. Added 2026-12-17. |

## `indicators.json`
```json
{
  "feed": "trapline-ioc",
  "generated": "2026-09-15T19:14:39+00:00",
  "count": 55,
  "license": "CC-BY-4.0",
  "description": "...",
  "indicators": [
    {
      "ip": "217.60.241.51",
      "category": "canary-aws-key",
      "categories": ["canary-aws-key"],
      "confidence": 98,
      "first_seen": "2026-09-15",
      "last_seen": "2026-09-15",
      "tags": ["canary", "cloud-abuse", "credential-abuse", "honeypot"],
      "evidence": ["canary:planted-key-used"]
    }
  ]
}
```

## `feeds/` — AI-threat sub-feeds
Focused, all-time cumulative views regenerated with every build. Same schema as the
top-level files, filtered to the AI-targeting activity that is this feed's reason to exist.

| File | Membership |
|---|---|
| `feeds/ai-infra.txt` / `.csv` | Attacked AI infrastructure: drove an exposed-AI decoy (Ollama/vLLM/llama.cpp/Jupyter/Ray), ran GPU/AI-hardware recon, or used a credential planted on an AI box. |
| `feeds/gpu-probing.txt` | Ran GPU / AI-hardware reconnaissance (`nvidia-smi`, `lspci \| grep nvidia`). |
| `feeds/llmjacking.txt` / `.csv` | Used a cloud credential planted in an AI server's `.env` — canary-confirmed (confidence 98). |

The `.txt` files are one IP per line with `#` comment headers; the `.csv` files use the
same columns as `indicators.csv`. `feeds/artex.csv` adds one: `artex_grade`, `code` when
text from ARTEX's own source reached us (`artex:prompt`, `artex:default-ua`), otherwise
`claimed`.

## `manifest.json`
Build metadata: `feed`, `generated`, `count`, `days`, `first_day`, `last_day`, `license`,
plus a count for each sub-feed (`ai_infra`, `gpu_probing`, `llmjacking`) and a `subfeeds`
object. Poll this to detect updates cheaply.

## Categories

| Category | Meaning |
|---|---|
| `ssh-bruteforce` | Tried credentials against the SSH decoy. |
| `redis-exploit` | Ran exploitation commands against the Redis decoy. |
| `ollama-abuse` / `llamacpp-abuse` / `vllm-abuse` | Drove an exposed-AI decoy's API. |
| `jupyter-*` / `ray-*` | Hit the Jupyter or Ray decoy's execution surface. |
| `canary-aws-key` | Used a planted AWS credential (highest confidence). |
| `payload-host` | A stage-2 host named inside a captured attack payload. |

Notable tags: **`gpu-probing`** — the source ran GPU / AI-hardware reconnaissance (e.g. `lspci | grep nvidia`, `nvidia-smi`), hunting for AI infrastructure. **`canary`** — used one of our planted canary credentials.

## Evidence

Every name the feed puts on an IP is a claim. `evidence` says what we saw behind it, as
`name:what-we-saw`. Codes only: no payloads, credentials or detection details. The codes
are derived from `tags`, so a record tagged before a code existed shows only what its other
tags prove, never more.

| Code | What we saw |
|---|---|
| `canary:planted-key-used` | A credential we planted, which nobody legitimate holds, was used at the real provider (a canary alert). The strongest evidence we have. |
| `canary:planted-key-replayed` | A credential we planted was sent back to one of our decoys. |
| `nemesiis:injection-request` | The NemesIIS code-injection request itself (CVE-2026-142748). |
| `nemesiis:exploit-payload` | Its injected command did more than print a check marker. |
| `php2shell:upload-progress-field` | The Session Upload Progress field php2shell needs (CVE-2026-109618 / 109619). This field is the whole public signature, and it is older than the CVE. |
| `php-session-lfi:upload-field+session-include` | The same field, then an include of the session file it writes (`?page=/tmp/sess_<id>`): the years-old LFI chain. Not counted as php2shell. |
| `artex:prompt` | ARTEX's own goal-decomposer prompt or worker variables, sent to one of our models. Proof the client runs ARTEX code. |
| `artex:default-ua` | A user agent ARTEX's own code sets (`artex-enrich/`, `norma/`). |
| `artex:self-named` | A user agent naming ARTEX that no ARTEX version sets. A claim, not proof. |
| `artex:named-artifact` | Something it created on a decoy and named after ARTEX (a container, a file, a nonce). A claim. |
| `artex:unrecorded` | Tagged ARTEX before evidence was recorded. Treat as a claim. |
| `prompt-abuse:prompt-sent` | Sent a real prompt to one of our model endpoints. |
| `gpu-probing:gpu-recon-command` | Ran a GPU / AI-hardware command (`nvidia-smi`, `lspci \| grep nvidia`, …). |
| `research-scanner:published-range` | The address is in a scanner organisation's published range ([`allowlist.txt`](allowlist.txt)). |
| `payload-host:named-in-payload` | Named inside a captured attack payload (a download host); never seen connecting to us. |
