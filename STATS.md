# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7407 attackers** · **1,918,703 hostile actions** · covering 100 day(s) through 2026-12-21

| signal | count |
|---|---|
| GPU / AI-hardware probing | 430 |
| Used a planted canary credential | 557 |
| Seen on more than one sensor | 403 |
| Stage-2 hosts named in payloads | 90 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14744 |
| `ssh-bruteforce` | 2506 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 489 |
| `llamacpp-abuse` | 429 |
| `litellm-key-replay` | 382 |
| `docker-abuse` | 357 |
| `redis-exploit` | 302 |
| `ollama-abuse` | 255 |
| `php-nemesiis` | 95 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4136 |
| `mcp` | 941 |
| `llamacpp` | 833 |
| `litellm` | 607 |
| `vllm` | 523 |
| `docker` | 489 |
| `ollama` | 473 |
| `redis` | 320 |
| `jupyter` | 308 |
| `php` | 235 |
| `hfhub` | 206 |
| `ray` | 143 |
| `iis` | 101 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2296 |
| `345gs5662d34` | 1109 |
| `admin` | 1102 |
| `ubuntu` | 470 |
| `guest` | 300 |
| `ftpuser` | 296 |
| `user` | 236 |
| `ftp` | 208 |
| `config` | 192 |
| `test` | 180 |
| `george` | 172 |
| `bin` | 171 |
| `1234` | 169 |
| `anton` | 168 |
| `installer` | 168 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1189 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1096 |
| `123` | 703 |
| `1234` | 612 |
| `admin` | 535 |
| `12345678` | 477 |
| `12345` | 427 |
| `admin123` | 327 |
| `1` | 325 |
| `P@ssw0rd` | 309 |
| `1111` | 211 |
| `admin@123` | 196 |
| `abc123` | 192 |
| `abcd1234` | 192 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1719 |
| `cat` | 1456 |
| `echo` | 1450 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1257 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 919 |
| `chat` | 416 |
| `container_create` | 317 |


_Generated from first-party honeypot capture. CC BY 4.0._
