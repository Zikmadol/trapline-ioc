# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7416 attackers** · **1,918,985 hostile actions** · covering 100 day(s) through 2026-12-21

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
| `ssh-bruteforce` | 2508 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 489 |
| `llamacpp-abuse` | 429 |
| `litellm-key-replay` | 382 |
| `docker-abuse` | 360 |
| `redis-exploit` | 306 |
| `ollama-abuse` | 255 |
| `php-nemesiis` | 95 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4138 |
| `mcp` | 941 |
| `llamacpp` | 834 |
| `litellm` | 608 |
| `vllm` | 524 |
| `docker` | 492 |
| `ollama` | 473 |
| `redis` | 324 |
| `jupyter` | 309 |
| `php` | 235 |
| `hfhub` | 207 |
| `ray` | 143 |
| `iis` | 102 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2297 |
| `345gs5662d34` | 1109 |
| `admin` | 1103 |
| `ubuntu` | 470 |
| `guest` | 301 |
| `ftpuser` | 297 |
| `user` | 236 |
| `ftp` | 209 |
| `config` | 193 |
| `test` | 180 |
| `george` | 173 |
| `bin` | 172 |
| `1234` | 170 |
| `anton` | 169 |
| `installer` | 169 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1190 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1096 |
| `123` | 703 |
| `1234` | 613 |
| `admin` | 536 |
| `12345678` | 478 |
| `12345` | 428 |
| `admin123` | 328 |
| `1` | 325 |
| `P@ssw0rd` | 310 |
| `1111` | 212 |
| `admin@123` | 197 |
| `abc123` | 193 |
| `abcd1234` | 193 |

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
| `container_create` | 319 |


_Generated from first-party honeypot capture. CC BY 4.0._
