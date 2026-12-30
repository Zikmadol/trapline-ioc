# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8661 attackers** · **2,043,098 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 545 |
| Used a planted canary credential | 679 |
| Seen on more than one sensor | 507 |
| Stage-2 hosts named in payloads | 105 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14996 |
| `ssh-bruteforce` | 2914 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 511 |
| `redis-exploit` | 491 |
| `docker-abuse` | 489 |
| `llamacpp-abuse` | 471 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 295 |
| `php-nemesiis` | 176 |
| `iis-nemesiis` | 111 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4572 |
| `mcp` | 1040 |
| `llamacpp` | 963 |
| `litellm` | 748 |
| `docker` | 679 |
| `vllm` | 619 |
| `ollama` | 558 |
| `redis` | 514 |
| `jupyter` | 391 |
| `php` | 380 |
| `hfhub` | 259 |
| `iis` | 251 |
| `ray` | 168 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2524 |
| `admin` | 1258 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 495 |
| `ftpuser` | 335 |
| `guest` | 325 |
| `user` | 253 |
| `ftp` | 229 |
| `config` | 212 |
| `george` | 194 |
| `bin` | 193 |
| `test` | 192 |
| `1234` | 189 |
| `anton` | 189 |
| `installer` | 189 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1384 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 828 |
| `1234` | 744 |
| `admin` | 582 |
| `12345678` | 553 |
| `12345` | 473 |
| `1` | 366 |
| `admin123` | 352 |
| `P@ssw0rd` | 346 |
| `1111` | 234 |
| `admin@123` | 218 |
| `abc123` | 212 |
| `abcd1234` | 211 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1767 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1272 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 995 |
| `chat` | 487 |
| `container_create` | 459 |


_Generated from first-party honeypot capture. CC BY 4.0._
