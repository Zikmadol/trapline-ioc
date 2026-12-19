# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7181 attackers** · **1,901,671 hostile actions** · covering 98 day(s) through 2026-12-19

| signal | count |
|---|---|
| GPU / AI-hardware probing | 426 |
| Used a planted canary credential | 530 |
| Seen on more than one sensor | 381 |
| Stage-2 hosts named in payloads | 77 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14690 |
| `ssh-bruteforce` | 2448 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 485 |
| `llamacpp-abuse` | 421 |
| `litellm-key-replay` | 373 |
| `docker-abuse` | 341 |
| `redis-exploit` | 268 |
| `ollama-abuse` | 243 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 70 |
| `php-nemesiis` | 67 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4066 |
| `mcp` | 920 |
| `llamacpp` | 805 |
| `litellm` | 588 |
| `vllm` | 504 |
| `docker` | 462 |
| `ollama` | 457 |
| `jupyter` | 294 |
| `redis` | 284 |
| `hfhub` | 199 |
| `php` | 188 |
| `ray` | 134 |
| `iis` | 74 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2239 |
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
| `admin` | 527 |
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
| `uname` | 1712 |
| `cat` | 1449 |
| `cd` | 1445 |
| `echo` | 1443 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1253 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 906 |
| `chat` | 395 |
| `container_create` | 298 |


_Generated from first-party honeypot capture. CC BY 4.0._
