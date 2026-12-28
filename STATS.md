# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8347 attackers** · **2,010,573 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 520 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 474 |
| Stage-2 hosts named in payloads | 101 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14888 |
| `ssh-bruteforce` | 2795 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 505 |
| `llamacpp-abuse` | 461 |
| `docker-abuse` | 455 |
| `litellm-key-replay` | 445 |
| `redis-exploit` | 426 |
| `ollama-abuse` | 287 |
| `php-nemesiis` | 160 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 97 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4445 |
| `mcp` | 1019 |
| `llamacpp` | 941 |
| `litellm` | 725 |
| `docker` | 635 |
| `vllm` | 599 |
| `ollama` | 535 |
| `redis` | 447 |
| `jupyter` | 377 |
| `php` | 336 |
| `hfhub` | 247 |
| `iis` | 227 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2477 |
| `admin` | 1193 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 479 |
| `ftpuser` | 321 |
| `guest` | 318 |
| `user` | 240 |
| `ftp` | 223 |
| `config` | 207 |
| `bin` | 188 |
| `george` | 188 |
| `test` | 186 |
| `1234` | 184 |
| `anton` | 184 |
| `guest1` | 183 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1336 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 797 |
| `1234` | 708 |
| `admin` | 562 |
| `12345678` | 536 |
| `12345` | 454 |
| `1` | 352 |
| `admin123` | 343 |
| `P@ssw0rd` | 339 |
| `1111` | 228 |
| `admin@123` | 212 |
| `abc123` | 207 |
| `abcd1234` | 206 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1758 |
| `cat` | 1487 |
| `echo` | 1485 |
| `cd` | 1452 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 982 |
| `chat` | 471 |
| `container_create` | 421 |


_Generated from first-party honeypot capture. CC BY 4.0._
