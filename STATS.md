# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7226 attackers** · **1,903,747 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 426 |
| Used a planted canary credential | 539 |
| Seen on more than one sensor | 385 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14703 |
| `ssh-bruteforce` | 2452 |
| `ssh-exploit` | 1548 |
| `mcp-abuse` | 486 |
| `llamacpp-abuse` | 423 |
| `litellm-key-replay` | 376 |
| `docker-abuse` | 341 |
| `redis-exploit` | 275 |
| `ollama-abuse` | 246 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 75 |
| `ollama-key-replay` | 72 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4073 |
| `mcp` | 926 |
| `llamacpp` | 811 |
| `litellm` | 594 |
| `vllm` | 509 |
| `ollama` | 463 |
| `docker` | 463 |
| `jupyter` | 298 |
| `redis` | 292 |
| `hfhub` | 202 |
| `php` | 199 |
| `ray` | 135 |
| `iis` | 82 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2243 |
| `345gs5662d34` | 1109 |
| `admin` | 1080 |
| `ubuntu` | 468 |
| `guest` | 296 |
| `ftpuser` | 292 |
| `user` | 234 |
| `ftp` | 204 |
| `config` | 188 |
| `test` | 180 |
| `george` | 168 |
| `bin` | 167 |
| `1234` | 165 |
| `anton` | 164 |
| `installer` | 164 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1181 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 608 |
| `admin` | 528 |
| `12345678` | 471 |
| `12345` | 423 |
| `1` | 325 |
| `admin123` | 323 |
| `P@ssw0rd` | 307 |
| `1111` | 207 |
| `admin@123` | 192 |
| `password` | 188 |
| `abc123` | 188 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1713 |
| `cat` | 1450 |
| `cd` | 1445 |
| `echo` | 1444 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1254 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 908 |
| `chat` | 401 |
| `container_create` | 298 |


_Generated from first-party honeypot capture. CC BY 4.0._
