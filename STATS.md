# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7314 attackers** · **1,909,582 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 428 |
| Used a planted canary credential | 553 |
| Seen on more than one sensor | 395 |
| Stage-2 hosts named in payloads | 84 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14723 |
| `ssh-bruteforce` | 2476 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 487 |
| `llamacpp-abuse` | 426 |
| `litellm-key-replay` | 380 |
| `docker-abuse` | 348 |
| `redis-exploit` | 286 |
| `ollama-abuse` | 249 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 84 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4096 |
| `mcp` | 934 |
| `llamacpp` | 824 |
| `litellm` | 604 |
| `vllm` | 517 |
| `docker` | 472 |
| `ollama` | 468 |
| `redis` | 305 |
| `jupyter` | 303 |
| `php` | 210 |
| `hfhub` | 204 |
| `ray` | 140 |
| `iis` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2264 |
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
| `123456` | 1185 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 610 |
| `admin` | 532 |
| `12345678` | 474 |
| `12345` | 425 |
| `1` | 325 |
| `admin123` | 325 |
| `P@ssw0rd` | 308 |
| `1111` | 209 |
| `admin@123` | 194 |
| `abc123` | 190 |
| `abcd1234` | 190 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1716 |
| `cat` | 1452 |
| `echo` | 1446 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1254 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 911 |
| `chat` | 408 |
| `container_create` | 305 |


_Generated from first-party honeypot capture. CC BY 4.0._
