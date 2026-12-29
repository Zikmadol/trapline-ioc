# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8521 attackers** · **2,027,860 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 536 |
| Used a planted canary credential | 649 |
| Seen on more than one sensor | 493 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14921 |
| `ssh-bruteforce` | 2862 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 475 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 463 |
| `litellm-key-replay` | 449 |
| `ollama-abuse` | 290 |
| `php-nemesiis` | 169 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 105 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4515 |
| `mcp` | 1026 |
| `llamacpp` | 956 |
| `litellm` | 735 |
| `docker` | 660 |
| `vllm` | 607 |
| `ollama` | 544 |
| `redis` | 486 |
| `jupyter` | 383 |
| `php` | 364 |
| `hfhub` | 254 |
| `iis` | 238 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2508 |
| `admin` | 1229 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 488 |
| `ftpuser` | 329 |
| `guest` | 323 |
| `user` | 243 |
| `ftp` | 226 |
| `config` | 210 |
| `test` | 192 |
| `bin` | 191 |
| `george` | 191 |
| `1234` | 187 |
| `anton` | 187 |
| `installer` | 187 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1367 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 818 |
| `1234` | 730 |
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
| `canary_env` | 991 |
| `chat` | 480 |
| `container_create` | 444 |


_Generated from first-party honeypot capture. CC BY 4.0._
