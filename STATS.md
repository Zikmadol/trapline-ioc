# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7648 attackers** · **1,935,362 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 452 |
| Used a planted canary credential | 590 |
| Seen on more than one sensor | 419 |
| Stage-2 hosts named in payloads | 92 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14794 |
| `ssh-bruteforce` | 2592 |
| `ssh-exploit` | 1547 |
| `mcp-abuse` | 492 |
| `llamacpp-abuse` | 437 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 381 |
| `redis-exploit` | 330 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 107 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4234 |
| `mcp` | 956 |
| `llamacpp` | 854 |
| `litellm` | 627 |
| `vllm` | 537 |
| `docker` | 521 |
| `ollama` | 481 |
| `redis` | 348 |
| `jupyter` | 316 |
| `php` | 261 |
| `hfhub` | 214 |
| `ray` | 146 |
| `iis` | 139 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2377 |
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
| `345gs5662d34` | 1102 |
| `3245gs5662d34` | 1095 |
| `123` | 726 |
| `1234` | 642 |
| `admin` | 542 |
| `12345678` | 510 |
| `12345` | 431 |
| `admin123` | 332 |
| `1` | 328 |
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
| `canary_env` | 929 |
| `chat` | 425 |
| `container_create` | 340 |


_Generated from first-party honeypot capture. CC BY 4.0._
