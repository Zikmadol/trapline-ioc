# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8596 attackers** · **2,033,892 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 540 |
| Used a planted canary credential | 665 |
| Seen on more than one sensor | 498 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14949 |
| `ssh-bruteforce` | 2900 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 479 |
| `redis-exploit` | 476 |
| `llamacpp-abuse` | 469 |
| `litellm-key-replay` | 451 |
| `ollama-abuse` | 293 |
| `php-nemesiis` | 170 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4556 |
| `mcp` | 1030 |
| `llamacpp` | 957 |
| `litellm` | 741 |
| `docker` | 665 |
| `vllm` | 613 |
| `ollama` | 549 |
| `redis` | 499 |
| `jupyter` | 388 |
| `php` | 367 |
| `hfhub` | 255 |
| `iis` | 245 |
| `ray` | 166 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2518 |
| `admin` | 1247 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 493 |
| `ftpuser` | 332 |
| `guest` | 324 |
| `user` | 251 |
| `ftp` | 227 |
| `config` | 211 |
| `bin` | 192 |
| `george` | 192 |
| `test` | 191 |
| `1234` | 188 |
| `anton` | 188 |
| `installer` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1373 |
| `345gs5662d34` | 1096 |
| `3245gs5662d34` | 1091 |
| `123` | 822 |
| `1234` | 739 |
| `admin` | 580 |
| `12345678` | 551 |
| `12345` | 471 |
| `1` | 363 |
| `admin123` | 351 |
| `P@ssw0rd` | 343 |
| `1111` | 232 |
| `admin@123` | 216 |
| `abc123` | 211 |
| `abcd1234` | 210 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1766 |
| `echo` | 1493 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1270 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 993 |
| `chat` | 482 |
| `container_create` | 449 |


_Generated from first-party honeypot capture. CC BY 4.0._
