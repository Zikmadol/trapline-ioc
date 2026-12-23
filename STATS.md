# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7666 attackers** · **1,937,536 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 454 |
| Used a planted canary credential | 591 |
| Seen on more than one sensor | 422 |
| Stage-2 hosts named in payloads | 93 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14794 |
| `ssh-bruteforce` | 2594 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 493 |
| `llamacpp-abuse` | 440 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 383 |
| `redis-exploit` | 334 |
| `ollama-abuse` | 257 |
| `php-nemesiis` | 107 |
| `jupyter-abuse` | 91 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4237 |
| `mcp` | 960 |
| `llamacpp` | 858 |
| `litellm` | 629 |
| `vllm` | 539 |
| `docker` | 523 |
| `ollama` | 483 |
| `redis` | 352 |
| `jupyter` | 321 |
| `php` | 263 |
| `hfhub` | 216 |
| `ray` | 146 |
| `iis` | 140 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2379 |
| `admin` | 1111 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 472 |
| `guest` | 305 |
| `ftpuser` | 300 |
| `user` | 237 |
| `ftp` | 212 |
| `config` | 196 |
| `test` | 180 |
| `george` | 176 |
| `bin` | 175 |
| `1234` | 173 |
| `anton` | 172 |
| `installer` | 172 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1223 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 726 |
| `1234` | 642 |
| `admin` | 542 |
| `12345678` | 510 |
| `12345` | 431 |
| `admin123` | 332 |
| `1` | 329 |
| `P@ssw0rd` | 315 |
| `1111` | 216 |
| `admin@123` | 200 |
| `abc123` | 196 |
| `abcd1234` | 196 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1729 |
| `cat` | 1464 |
| `echo` | 1459 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 931 |
| `chat` | 428 |
| `container_create` | 342 |


_Generated from first-party honeypot capture. CC BY 4.0._
