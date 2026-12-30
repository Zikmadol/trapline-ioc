# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8693 attackers** · **2,046,231 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 546 |
| Used a planted canary credential | 680 |
| Seen on more than one sensor | 510 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15016 |
| `ssh-bruteforce` | 2923 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 513 |
| `redis-exploit` | 499 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 472 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 296 |
| `php-nemesiis` | 176 |
| `iis-nemesiis` | 113 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4582 |
| `mcp` | 1043 |
| `llamacpp` | 968 |
| `litellm` | 752 |
| `docker` | 682 |
| `vllm` | 621 |
| `ollama` | 562 |
| `redis` | 522 |
| `jupyter` | 392 |
| `php` | 380 |
| `hfhub` | 260 |
| `iis` | 254 |
| `ray` | 169 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2534 |
| `admin` | 1265 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 497 |
| `ftpuser` | 335 |
| `guest` | 326 |
| `user` | 253 |
| `ftp` | 229 |
| `config` | 212 |
| `test` | 197 |
| `george` | 194 |
| `bin` | 193 |
| `1234` | 189 |
| `anton` | 189 |
| `installer` | 189 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1391 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 835 |
| `1234` | 747 |
| `admin` | 582 |
| `12345678` | 553 |
| `12345` | 477 |
| `1` | 367 |
| `admin123` | 352 |
| `P@ssw0rd` | 348 |
| `1111` | 234 |
| `admin@123` | 218 |
| `abc123` | 212 |
| `abcd1234` | 211 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1769 |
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
| `canary_env` | 997 |
| `chat` | 492 |
| `container_create` | 462 |


_Generated from first-party honeypot capture. CC BY 4.0._
