# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8727 attackers** · **2,049,728 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 549 |
| Used a planted canary credential | 688 |
| Seen on more than one sensor | 518 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15044 |
| `ssh-bruteforce` | 2938 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 514 |
| `redis-exploit` | 504 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 472 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 296 |
| `php-nemesiis` | 180 |
| `iis-nemesiis` | 115 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4594 |
| `mcp` | 1047 |
| `llamacpp` | 970 |
| `litellm` | 753 |
| `docker` | 683 |
| `vllm` | 623 |
| `ollama` | 562 |
| `redis` | 527 |
| `jupyter` | 396 |
| `php` | 388 |
| `hfhub` | 262 |
| `iis` | 259 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2537 |
| `admin` | 1272 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 501 |
| `ftpuser` | 338 |
| `guest` | 328 |
| `user` | 255 |
| `ftp` | 230 |
| `config` | 213 |
| `test` | 197 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1401 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 839 |
| `1234` | 754 |
| `admin` | 584 |
| `12345678` | 558 |
| `12345` | 479 |
| `1` | 372 |
| `admin123` | 354 |
| `P@ssw0rd` | 351 |
| `1111` | 236 |
| `admin@123` | 219 |
| `abc123` | 213 |
| `abcd1234` | 212 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1770 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1273 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 998 |
| `chat` | 492 |
| `container_create` | 463 |


_Generated from first-party honeypot capture. CC BY 4.0._
