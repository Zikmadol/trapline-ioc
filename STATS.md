# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7883 attackers** · **1,958,713 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 465 |
| Used a planted canary credential | 611 |
| Seen on more than one sensor | 433 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14825 |
| `ssh-bruteforce` | 2661 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 444 |
| `litellm-key-replay` | 436 |
| `docker-abuse` | 398 |
| `redis-exploit` | 349 |
| `ollama-abuse` | 259 |
| `php-nemesiis` | 115 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 79 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4298 |
| `mcp` | 968 |
| `llamacpp` | 870 |
| `litellm` | 680 |
| `docker` | 571 |
| `vllm` | 551 |
| `ollama` | 489 |
| `redis` | 367 |
| `jupyter` | 331 |
| `php` | 274 |
| `hfhub` | 221 |
| `iis` | 163 |
| `ray` | 148 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2435 |
| `admin` | 1144 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 307 |
| `ftpuser` | 302 |
| `user` | 237 |
| `ftp` | 214 |
| `config` | 198 |
| `test` | 180 |
| `george` | 178 |
| `bin` | 177 |
| `1234` | 175 |
| `anton` | 174 |
| `installer` | 174 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1227 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 727 |
| `1234` | 674 |
| `admin` | 546 |
| `12345678` | 512 |
| `12345` | 433 |
| `admin123` | 334 |
| `1` | 331 |
| `P@ssw0rd` | 316 |
| `1111` | 218 |
| `admin@123` | 202 |
| `abc123` | 198 |
| `abcd1234` | 197 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1731 |
| `cat` | 1465 |
| `echo` | 1460 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 939 |
| `chat` | 433 |
| `container_create` | 358 |


_Generated from first-party honeypot capture. CC BY 4.0._
