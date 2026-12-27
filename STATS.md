# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8203 attackers** · **1,989,542 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 502 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 466 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14873 |
| `ssh-bruteforce` | 2747 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 455 |
| `litellm-key-replay` | 439 |
| `docker-abuse` | 438 |
| `redis-exploit` | 407 |
| `ollama-abuse` | 279 |
| `php-nemesiis` | 147 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 90 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4394 |
| `mcp` | 1008 |
| `llamacpp` | 927 |
| `litellm` | 711 |
| `docker` | 615 |
| `vllm` | 590 |
| `ollama` | 522 |
| `redis` | 427 |
| `jupyter` | 370 |
| `php` | 319 |
| `hfhub` | 240 |
| `iis` | 211 |
| `ray` | 156 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2447 |
| `admin` | 1165 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 470 |
| `guest` | 313 |
| `ftpuser` | 311 |
| `user` | 237 |
| `ftp` | 220 |
| `config` | 204 |
| `george` | 185 |
| `bin` | 184 |
| `1234` | 181 |
| `anton` | 181 |
| `test` | 180 |
| `guest1` | 180 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1294 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 773 |
| `1234` | 685 |
| `admin` | 557 |
| `12345678` | 525 |
| `12345` | 442 |
| `admin123` | 340 |
| `1` | 332 |
| `P@ssw0rd` | 328 |
| `1111` | 224 |
| `admin@123` | 208 |
| `abc123` | 204 |
| `abcd1234` | 203 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1749 |
| `cat` | 1481 |
| `echo` | 1478 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1238 |
| `whoami` | 1233 |
| `df` | 1231 |
| `top` | 1229 |
| `w` | 1228 |
| `canary_env` | 974 |
| `chat` | 461 |
| `container_create` | 399 |


_Generated from first-party honeypot capture. CC BY 4.0._
