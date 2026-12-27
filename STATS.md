# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8137 attackers** · **1,985,876 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 499 |
| Used a planted canary credential | 630 |
| Seen on more than one sensor | 460 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14863 |
| `ssh-bruteforce` | 2735 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 500 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 436 |
| `docker-abuse` | 435 |
| `redis-exploit` | 398 |
| `ollama-abuse` | 272 |
| `php-nemesiis` | 140 |
| `jupyter-abuse` | 102 |
| `iis-nemesiis` | 87 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4377 |
| `mcp` | 1001 |
| `llamacpp` | 913 |
| `litellm` | 697 |
| `docker` | 610 |
| `vllm` | 585 |
| `ollama` | 516 |
| `redis` | 418 |
| `jupyter` | 362 |
| `php` | 309 |
| `hfhub` | 235 |
| `iis` | 201 |
| `ray` | 154 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2450 |
| `admin` | 1160 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 313 |
| `ftpuser` | 310 |
| `user` | 234 |
| `ftp` | 220 |
| `config` | 204 |
| `george` | 185 |
| `bin` | 183 |
| `1234` | 181 |
| `anton` | 181 |
| `test` | 180 |
| `guest1` | 180 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1280 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 766 |
| `1234` | 681 |
| `admin` | 556 |
| `12345678` | 523 |
| `12345` | 439 |
| `admin123` | 340 |
| `1` | 332 |
| `P@ssw0rd` | 324 |
| `1111` | 224 |
| `admin@123` | 208 |
| `abc123` | 204 |
| `abcd1234` | 203 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1745 |
| `cat` | 1477 |
| `echo` | 1474 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 959 |
| `chat` | 451 |
| `container_create` | 396 |


_Generated from first-party honeypot capture. CC BY 4.0._
