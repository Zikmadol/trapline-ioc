# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8178 attackers** · **1,988,183 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 501 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 465 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14869 |
| `ssh-bruteforce` | 2744 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 501 |
| `llamacpp-abuse` | 454 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 436 |
| `redis-exploit` | 405 |
| `ollama-abuse` | 272 |
| `php-nemesiis` | 144 |
| `jupyter-abuse` | 104 |
| `iis-nemesiis` | 89 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4389 |
| `mcp` | 1006 |
| `llamacpp` | 923 |
| `litellm` | 709 |
| `docker` | 612 |
| `vllm` | 589 |
| `ollama` | 516 |
| `redis` | 425 |
| `jupyter` | 368 |
| `php` | 316 |
| `hfhub` | 238 |
| `iis` | 207 |
| `ray` | 155 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2448 |
| `admin` | 1162 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 472 |
| `guest` | 313 |
| `ftpuser` | 311 |
| `user` | 235 |
| `ftp` | 220 |
| `config` | 204 |
| `george` | 185 |
| `bin` | 184 |
| `test` | 181 |
| `1234` | 181 |
| `anton` | 181 |
| `guest1` | 180 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1289 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 770 |
| `1234` | 684 |
| `admin` | 557 |
| `12345678` | 525 |
| `12345` | 441 |
| `admin123` | 340 |
| `1` | 332 |
| `P@ssw0rd` | 327 |
| `1111` | 224 |
| `admin@123` | 208 |
| `abc123` | 204 |
| `abcd1234` | 203 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1747 |
| `cat` | 1479 |
| `echo` | 1476 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1237 |
| `whoami` | 1233 |
| `df` | 1231 |
| `top` | 1228 |
| `w` | 1228 |
| `canary_env` | 971 |
| `chat` | 454 |
| `container_create` | 397 |


_Generated from first-party honeypot capture. CC BY 4.0._
