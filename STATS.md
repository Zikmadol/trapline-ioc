# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8061 attackers** · **1,979,931 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 487 |
| Used a planted canary credential | 625 |
| Seen on more than one sensor | 452 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14847 |
| `ssh-bruteforce` | 2714 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 449 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 425 |
| `redis-exploit` | 388 |
| `ollama-abuse` | 266 |
| `php-nemesiis` | 127 |
| `jupyter-abuse` | 99 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4353 |
| `mcp` | 986 |
| `llamacpp` | 897 |
| `litellm` | 693 |
| `docker` | 599 |
| `vllm` | 573 |
| `ollama` | 506 |
| `redis` | 408 |
| `jupyter` | 349 |
| `php` | 293 |
| `hfhub` | 233 |
| `iis` | 187 |
| `ray` | 153 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2452 |
| `admin` | 1152 |
| `345gs5662d34` | 1111 |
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
| `123456` | 1260 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 754 |
| `1234` | 678 |
| `admin` | 553 |
| `12345678` | 516 |
| `12345` | 437 |
| `admin123` | 337 |
| `1` | 331 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1740 |
| `cat` | 1473 |
| `echo` | 1469 |
| `cd` | 1448 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 951 |
| `chat` | 443 |
| `container_create` | 384 |


_Generated from first-party honeypot capture. CC BY 4.0._
