# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8528 attackers** · **2,028,219 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 537 |
| Used a planted canary credential | 649 |
| Seen on more than one sensor | 493 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14921 |
| `ssh-bruteforce` | 2865 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 476 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 464 |
| `litellm-key-replay` | 449 |
| `ollama-abuse` | 290 |
| `php-nemesiis` | 169 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 105 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4518 |
| `mcp` | 1026 |
| `llamacpp` | 956 |
| `litellm` | 737 |
| `docker` | 661 |
| `vllm` | 607 |
| `ollama` | 544 |
| `redis` | 487 |
| `jupyter` | 383 |
| `php` | 364 |
| `hfhub` | 254 |
| `iis` | 238 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2509 |
| `admin` | 1230 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 488 |
| `ftpuser` | 331 |
| `guest` | 324 |
| `user` | 243 |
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
| `123456` | 1368 |
| `345gs5662d34` | 1097 |
| `3245gs5662d34` | 1091 |
| `123` | 818 |
| `1234` | 731 |
| `admin` | 574 |
| `12345678` | 546 |
| `12345` | 468 |
| `1` | 362 |
| `admin123` | 348 |
| `P@ssw0rd` | 343 |
| `1111` | 232 |
| `admin@123` | 216 |
| `abc123` | 211 |
| `abcd1234` | 210 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1765 |
| `echo` | 1492 |
| `cat` | 1491 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1269 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 991 |
| `chat` | 480 |
| `container_create` | 445 |


_Generated from first-party honeypot capture. CC BY 4.0._
