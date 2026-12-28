# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8420 attackers** · **2,014,744 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 526 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 480 |
| Stage-2 hosts named in payloads | 102 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14892 |
| `ssh-bruteforce` | 2834 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 507 |
| `llamacpp-abuse` | 465 |
| `docker-abuse` | 461 |
| `litellm-key-replay` | 446 |
| `redis-exploit` | 439 |
| `ollama-abuse` | 287 |
| `php-nemesiis` | 162 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 101 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4485 |
| `mcp` | 1021 |
| `llamacpp` | 949 |
| `litellm` | 728 |
| `docker` | 643 |
| `vllm` | 600 |
| `ollama` | 537 |
| `redis` | 461 |
| `jupyter` | 378 |
| `php` | 344 |
| `hfhub` | 250 |
| `iis` | 232 |
| `ray` | 163 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2490 |
| `admin` | 1213 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 486 |
| `ftpuser` | 326 |
| `guest` | 319 |
| `user` | 241 |
| `ftp` | 224 |
| `config` | 208 |
| `bin` | 189 |
| `george` | 189 |
| `test` | 188 |
| `1234` | 185 |
| `anton` | 185 |
| `installer` | 185 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1350 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 804 |
| `1234` | 720 |
| `admin` | 567 |
| `12345678` | 539 |
| `12345` | 459 |
| `1` | 359 |
| `admin123` | 345 |
| `P@ssw0rd` | 340 |
| `1111` | 230 |
| `admin@123` | 213 |
| `abc123` | 208 |
| `abcd1234` | 207 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1761 |
| `cat` | 1490 |
| `echo` | 1489 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1266 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 986 |
| `chat` | 474 |
| `container_create` | 428 |


_Generated from first-party honeypot capture. CC BY 4.0._
