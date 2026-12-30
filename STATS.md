# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8602 attackers** · **2,034,204 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 540 |
| Used a planted canary credential | 665 |
| Seen on more than one sensor | 499 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14951 |
| `ssh-bruteforce` | 2903 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 481 |
| `redis-exploit` | 477 |
| `llamacpp-abuse` | 469 |
| `litellm-key-replay` | 451 |
| `ollama-abuse` | 293 |
| `php-nemesiis` | 170 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4560 |
| `mcp` | 1031 |
| `llamacpp` | 957 |
| `litellm` | 742 |
| `docker` | 668 |
| `vllm` | 614 |
| `ollama` | 549 |
| `redis` | 500 |
| `jupyter` | 389 |
| `php` | 367 |
| `hfhub` | 256 |
| `iis` | 245 |
| `ray` | 166 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2520 |
| `admin` | 1252 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 493 |
| `ftpuser` | 332 |
| `guest` | 324 |
| `user` | 250 |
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
| `123456` | 1377 |
| `345gs5662d34` | 1096 |
| `3245gs5662d34` | 1091 |
| `123` | 823 |
| `1234` | 741 |
| `admin` | 580 |
| `12345678` | 551 |
| `12345` | 472 |
| `1` | 364 |
| `admin123` | 351 |
| `P@ssw0rd` | 343 |
| `1111` | 232 |
| `admin@123` | 216 |
| `abc123` | 211 |
| `abcd1234` | 210 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1767 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1271 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 993 |
| `chat` | 482 |
| `container_create` | 451 |


_Generated from first-party honeypot capture. CC BY 4.0._
