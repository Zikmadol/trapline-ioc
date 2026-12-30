# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8637 attackers** · **2,038,774 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 543 |
| Used a planted canary credential | 674 |
| Seen on more than one sensor | 504 |
| Stage-2 hosts named in payloads | 105 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14969 |
| `ssh-bruteforce` | 2910 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 510 |
| `docker-abuse` | 486 |
| `redis-exploit` | 484 |
| `llamacpp-abuse` | 470 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 294 |
| `php-nemesiis` | 173 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4567 |
| `mcp` | 1036 |
| `llamacpp` | 959 |
| `litellm` | 745 |
| `docker` | 675 |
| `vllm` | 615 |
| `ollama` | 553 |
| `redis` | 507 |
| `jupyter` | 390 |
| `php` | 373 |
| `hfhub` | 257 |
| `iis` | 248 |
| `ray` | 166 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2524 |
| `admin` | 1256 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 494 |
| `ftpuser` | 334 |
| `guest` | 324 |
| `user` | 252 |
| `ftp` | 228 |
| `config` | 211 |
| `test` | 193 |
| `george` | 193 |
| `bin` | 192 |
| `1234` | 188 |
| `anton` | 188 |
| `installer` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1380 |
| `345gs5662d34` | 1095 |
| `3245gs5662d34` | 1091 |
| `123` | 827 |
| `1234` | 743 |
| `admin` | 581 |
| `12345678` | 552 |
| `12345` | 472 |
| `1` | 366 |
| `admin123` | 351 |
| `P@ssw0rd` | 345 |
| `1111` | 233 |
| `admin@123` | 217 |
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
| `canary_env` | 995 |
| `chat` | 484 |
| `container_create` | 456 |


_Generated from first-party honeypot capture. CC BY 4.0._
