# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8074 attackers** · **1,980,629 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 487 |
| Used a planted canary credential | 628 |
| Seen on more than one sensor | 452 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14855 |
| `ssh-bruteforce` | 2720 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 425 |
| `redis-exploit` | 389 |
| `ollama-abuse` | 266 |
| `php-nemesiis` | 129 |
| `jupyter-abuse` | 98 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4359 |
| `mcp` | 987 |
| `llamacpp` | 899 |
| `litellm` | 693 |
| `docker` | 599 |
| `vllm` | 574 |
| `ollama` | 506 |
| `redis` | 409 |
| `jupyter` | 350 |
| `php` | 295 |
| `hfhub` | 233 |
| `iis` | 189 |
| `ray` | 153 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2450 |
| `admin` | 1152 |
| `345gs5662d34` | 1111 |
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
| `123456` | 1266 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 759 |
| `1234` | 678 |
| `admin` | 553 |
| `12345678` | 516 |
| `12345` | 437 |
| `admin123` | 337 |
| `1` | 331 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1741 |
| `cat` | 1474 |
| `echo` | 1470 |
| `cd` | 1448 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 951 |
| `chat` | 444 |
| `container_create` | 384 |


_Generated from first-party honeypot capture. CC BY 4.0._
