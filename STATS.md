# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8511 attackers** · **2,027,261 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 535 |
| Used a planted canary credential | 647 |
| Seen on more than one sensor | 492 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14916 |
| `ssh-bruteforce` | 2858 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 475 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 461 |
| `litellm-key-replay` | 449 |
| `ollama-abuse` | 289 |
| `php-nemesiis` | 168 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 105 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4511 |
| `mcp` | 1025 |
| `llamacpp` | 956 |
| `litellm` | 735 |
| `docker` | 660 |
| `vllm` | 605 |
| `ollama` | 543 |
| `redis` | 484 |
| `jupyter` | 383 |
| `php` | 362 |
| `hfhub` | 253 |
| `iis` | 238 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2506 |
| `admin` | 1227 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 488 |
| `ftpuser` | 329 |
| `guest` | 321 |
| `user` | 242 |
| `ftp` | 226 |
| `config` | 210 |
| `test` | 191 |
| `bin` | 191 |
| `george` | 191 |
| `1234` | 187 |
| `anton` | 187 |
| `installer` | 187 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1365 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 816 |
| `1234` | 729 |
| `admin` | 573 |
| `12345678` | 544 |
| `12345` | 466 |
| `1` | 362 |
| `admin123` | 347 |
| `P@ssw0rd` | 341 |
| `1111` | 231 |
| `admin@123` | 215 |
| `abc123` | 210 |
| `abcd1234` | 209 |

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
| `canary_env` | 990 |
| `chat` | 480 |
| `container_create` | 443 |


_Generated from first-party honeypot capture. CC BY 4.0._
