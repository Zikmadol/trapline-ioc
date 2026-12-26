# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8100 attackers** · **1,982,650 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 491 |
| Used a planted canary credential | 630 |
| Seen on more than one sensor | 457 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14858 |
| `ssh-bruteforce` | 2726 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 498 |
| `llamacpp-abuse` | 452 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 429 |
| `redis-exploit` | 391 |
| `ollama-abuse` | 269 |
| `php-nemesiis` | 132 |
| `jupyter-abuse` | 101 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4367 |
| `mcp` | 993 |
| `llamacpp` | 909 |
| `litellm` | 695 |
| `docker` | 605 |
| `vllm` | 581 |
| `ollama` | 511 |
| `redis` | 411 |
| `jupyter` | 356 |
| `php` | 301 |
| `hfhub` | 235 |
| `iis` | 195 |
| `ray` | 154 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2452 |
| `admin` | 1154 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 470 |
| `guest` | 312 |
| `ftpuser` | 307 |
| `user` | 234 |
| `ftp` | 219 |
| `config` | 203 |
| `george` | 184 |
| `bin` | 182 |
| `test` | 180 |
| `1234` | 180 |
| `anton` | 180 |
| `guest1` | 179 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1273 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 759 |
| `1234` | 679 |
| `admin` | 554 |
| `12345678` | 518 |
| `12345` | 438 |
| `admin123` | 338 |
| `1` | 332 |
| `P@ssw0rd` | 321 |
| `1111` | 223 |
| `admin@123` | 207 |
| `abc123` | 203 |
| `abcd1234` | 202 |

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
| `canary_env` | 955 |
| `chat` | 448 |
| `container_create` | 389 |


_Generated from first-party honeypot capture. CC BY 4.0._
