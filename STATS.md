# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8091 attackers** · **1,982,022 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 489 |
| Used a planted canary credential | 630 |
| Seen on more than one sensor | 455 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14858 |
| `ssh-bruteforce` | 2723 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 498 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 427 |
| `redis-exploit` | 390 |
| `ollama-abuse` | 268 |
| `php-nemesiis` | 131 |
| `jupyter-abuse` | 100 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4365 |
| `mcp` | 991 |
| `llamacpp` | 905 |
| `litellm` | 694 |
| `docker` | 603 |
| `vllm` | 579 |
| `ollama` | 509 |
| `redis` | 410 |
| `jupyter` | 354 |
| `php` | 299 |
| `hfhub` | 234 |
| `iis` | 193 |
| `ray` | 154 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2452 |
| `admin` | 1153 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 311 |
| `ftpuser` | 306 |
| `user` | 234 |
| `ftp` | 218 |
| `config` | 202 |
| `george` | 183 |
| `bin` | 181 |
| `test` | 180 |
| `1234` | 179 |
| `anton` | 179 |
| `guest1` | 178 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1269 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 759 |
| `1234` | 678 |
| `admin` | 553 |
| `12345678` | 517 |
| `12345` | 437 |
| `admin123` | 337 |
| `1` | 332 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1743 |
| `cat` | 1476 |
| `echo` | 1473 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 954 |
| `chat` | 446 |
| `container_create` | 386 |


_Generated from first-party honeypot capture. CC BY 4.0._
