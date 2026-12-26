# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8122 attackers** · **1,984,105 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 496 |
| Used a planted canary credential | 630 |
| Seen on more than one sensor | 457 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14863 |
| `ssh-bruteforce` | 2729 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 500 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 436 |
| `docker-abuse` | 434 |
| `redis-exploit` | 395 |
| `ollama-abuse` | 271 |
| `php-nemesiis` | 136 |
| `jupyter-abuse` | 101 |
| `iis-nemesiis` | 87 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4371 |
| `mcp` | 998 |
| `llamacpp` | 912 |
| `litellm` | 697 |
| `docker` | 608 |
| `vllm` | 584 |
| `ollama` | 515 |
| `redis` | 415 |
| `jupyter` | 359 |
| `php` | 305 |
| `hfhub` | 235 |
| `iis` | 200 |
| `ray` | 154 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2453 |
| `admin` | 1155 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 312 |
| `ftpuser` | 307 |
| `user` | 234 |
| `ftp` | 219 |
| `config` | 203 |
| `george` | 184 |
| `bin` | 182 |
| `test` | 180 |
| `1234` | 180 |
| `anton` | 180 |
| `guest1` | 179 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1275 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 760 |
| `1234` | 679 |
| `admin` | 555 |
| `12345678` | 518 |
| `12345` | 438 |
| `admin123` | 338 |
| `1` | 332 |
| `P@ssw0rd` | 321 |
| `1111` | 223 |
| `admin@123` | 207 |
| `abc123` | 203 |
| `abcd1234` | 202 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1744 |
| `cat` | 1476 |
| `echo` | 1473 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 958 |
| `chat` | 451 |
| `container_create` | 395 |


_Generated from first-party honeypot capture. CC BY 4.0._
