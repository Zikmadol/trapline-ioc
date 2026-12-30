# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8683 attackers** · **2,044,650 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 545 |
| Used a planted canary credential | 680 |
| Seen on more than one sensor | 510 |
| Stage-2 hosts named in payloads | 107 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15008 |
| `ssh-bruteforce` | 2921 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 513 |
| `redis-exploit` | 497 |
| `docker-abuse` | 490 |
| `llamacpp-abuse` | 471 |
| `litellm-key-replay` | 454 |
| `ollama-abuse` | 295 |
| `php-nemesiis` | 176 |
| `iis-nemesiis` | 113 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4580 |
| `mcp` | 1042 |
| `llamacpp` | 966 |
| `litellm` | 751 |
| `docker` | 681 |
| `vllm` | 620 |
| `ollama` | 561 |
| `redis` | 520 |
| `jupyter` | 392 |
| `php` | 380 |
| `hfhub` | 260 |
| `iis` | 253 |
| `ray` | 169 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2533 |
| `admin` | 1261 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 496 |
| `ftpuser` | 335 |
| `guest` | 326 |
| `user` | 254 |
| `ftp` | 229 |
| `config` | 212 |
| `george` | 194 |
| `test` | 193 |
| `bin` | 193 |
| `1234` | 189 |
| `anton` | 189 |
| `installer` | 189 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1388 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 831 |
| `1234` | 746 |
| `admin` | 582 |
| `12345678` | 553 |
| `12345` | 475 |
| `1` | 366 |
| `admin123` | 352 |
| `P@ssw0rd` | 347 |
| `1111` | 234 |
| `admin@123` | 218 |
| `abc123` | 212 |
| `abcd1234` | 211 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1768 |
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
| `canary_env` | 995 |
| `chat` | 491 |
| `container_create` | 460 |


_Generated from first-party honeypot capture. CC BY 4.0._
