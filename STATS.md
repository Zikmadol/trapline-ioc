# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8165 attackers** · **1,987,597 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 499 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 465 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14867 |
| `ssh-bruteforce` | 2740 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 500 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 435 |
| `redis-exploit` | 405 |
| `ollama-abuse` | 272 |
| `php-nemesiis` | 143 |
| `jupyter-abuse` | 104 |
| `iis-nemesiis` | 89 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4383 |
| `mcp` | 1005 |
| `llamacpp` | 920 |
| `litellm` | 708 |
| `docker` | 611 |
| `vllm` | 589 |
| `ollama` | 516 |
| `redis` | 425 |
| `jupyter` | 368 |
| `php` | 315 |
| `hfhub` | 238 |
| `iis` | 207 |
| `ray` | 155 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2448 |
| `admin` | 1162 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 313 |
| `ftpuser` | 310 |
| `user` | 235 |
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
| `123456` | 1283 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 768 |
| `1234` | 682 |
| `admin` | 557 |
| `12345678` | 523 |
| `12345` | 440 |
| `admin123` | 340 |
| `1` | 332 |
| `P@ssw0rd` | 325 |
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
| `canary_env` | 969 |
| `chat` | 451 |
| `container_create` | 396 |


_Generated from first-party honeypot capture. CC BY 4.0._
