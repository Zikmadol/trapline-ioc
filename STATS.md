# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7320 attackers** · **1,910,173 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 429 |
| Used a planted canary credential | 553 |
| Seen on more than one sensor | 396 |
| Stage-2 hosts named in payloads | 84 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14725 |
| `ssh-bruteforce` | 2478 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 487 |
| `llamacpp-abuse` | 426 |
| `litellm-key-replay` | 380 |
| `docker-abuse` | 348 |
| `redis-exploit` | 289 |
| `ollama-abuse` | 249 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 85 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4098 |
| `mcp` | 934 |
| `llamacpp` | 825 |
| `litellm` | 604 |
| `vllm` | 517 |
| `docker` | 472 |
| `ollama` | 468 |
| `redis` | 308 |
| `jupyter` | 303 |
| `php` | 212 |
| `hfhub` | 204 |
| `ray` | 141 |
| `iis` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2267 |
| `345gs5662d34` | 1109 |
| `admin` | 1084 |
| `ubuntu` | 468 |
| `guest` | 298 |
| `ftpuser` | 294 |
| `user` | 234 |
| `ftp` | 206 |
| `config` | 190 |
| `test` | 180 |
| `george` | 170 |
| `bin` | 169 |
| `1234` | 167 |
| `anton` | 166 |
| `installer` | 166 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1186 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 610 |
| `admin` | 532 |
| `12345678` | 474 |
| `12345` | 425 |
| `1` | 325 |
| `admin123` | 325 |
| `P@ssw0rd` | 307 |
| `1111` | 209 |
| `admin@123` | 194 |
| `abc123` | 190 |
| `abcd1234` | 190 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1717 |
| `cat` | 1453 |
| `echo` | 1447 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1255 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 911 |
| `chat` | 408 |
| `container_create` | 305 |


_Generated from first-party honeypot capture. CC BY 4.0._
