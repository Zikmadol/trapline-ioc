# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6813 attackers** · **1,881,585 hostile actions** · covering 95 day(s) through 2026-12-16

| signal | count |
|---|---|
| GPU / AI-hardware probing | 416 |
| Used a planted canary credential | 471 |
| Seen on more than one sensor | 348 |
| Stage-2 hosts named in payloads | 65 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14554 |
| `ssh-bruteforce` | 2419 |
| `ssh-exploit` | 1542 |
| `mcp-abuse` | 463 |
| `llamacpp-abuse` | 402 |
| `litellm-key-replay` | 355 |
| `docker-abuse` | 330 |
| `ollama-abuse` | 233 |
| `redis-exploit` | 211 |
| `jupyter-abuse` | 77 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4018 |
| `mcp` | 853 |
| `llamacpp` | 726 |
| `litellm` | 538 |
| `vllm` | 447 |
| `docker` | 432 |
| `ollama` | 361 |
| `jupyter` | 248 |
| `redis` | 223 |
| `hfhub` | 164 |
| `php` | 150 |
| `ray` | 109 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2220 |
| `345gs5662d34` | 1109 |
| `admin` | 1067 |
| `ubuntu` | 467 |
| `guest` | 289 |
| `ftpuser` | 285 |
| `user` | 234 |
| `ftp` | 196 |
| `test` | 181 |
| `config` | 181 |
| `george` | 161 |
| `bin` | 160 |
| `1234` | 158 |
| `anton` | 157 |
| `installer` | 157 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1168 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 599 |
| `admin` | 509 |
| `12345678` | 462 |
| `12345` | 416 |
| `1` | 323 |
| `admin123` | 315 |
| `P@ssw0rd` | 300 |
| `1111` | 198 |
| `password` | 185 |
| `admin@123` | 185 |
| `abcd1234` | 181 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1704 |
| `cat` | 1447 |
| `cd` | 1445 |
| `echo` | 1437 |
| `crontab` | 1367 |
| `lscpu` | 1360 |
| `ls` | 1251 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 868 |
| `chat` | 329 |
| `container_create` | 286 |


_Generated from first-party honeypot capture. CC BY 4.0._
