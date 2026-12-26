# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8086 attackers** · **1,981,619 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 489 |
| Used a planted canary credential | 629 |
| Seen on more than one sensor | 453 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14856 |
| `ssh-bruteforce` | 2722 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 498 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 427 |
| `redis-exploit` | 389 |
| `ollama-abuse` | 268 |
| `php-nemesiis` | 129 |
| `jupyter-abuse` | 100 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4364 |
| `mcp` | 990 |
| `llamacpp` | 904 |
| `litellm` | 693 |
| `docker` | 602 |
| `vllm` | 578 |
| `ollama` | 509 |
| `redis` | 409 |
| `jupyter` | 353 |
| `php` | 296 |
| `hfhub` | 233 |
| `iis` | 192 |
| `ray` | 153 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2452 |
| `admin` | 1153 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 311 |
| `ftpuser` | 306 |
| `user` | 234 |
| `ftp` | 218 |
| `config` | 202 |
| `george` | 183 |
| `bin` | 181 |
| `test` | 180 |
| `1234` | 179 |
| `anton` | 179 |
| `guest1` | 178 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1269 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 759 |
| `1234` | 678 |
| `admin` | 553 |
| `12345678` | 517 |
| `12345` | 437 |
| `admin123` | 337 |
| `1` | 332 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1742 |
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
| `canary_env` | 954 |
| `chat` | 446 |
| `container_create` | 386 |


_Generated from first-party honeypot capture. CC BY 4.0._
