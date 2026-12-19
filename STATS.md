# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7197 attackers** · **1,902,751 hostile actions** · covering 98 day(s) through 2026-12-19

| signal | count |
|---|---|
| GPU / AI-hardware probing | 426 |
| Used a planted canary credential | 533 |
| Seen on more than one sensor | 383 |
| Stage-2 hosts named in payloads | 77 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14694 |
| `ssh-bruteforce` | 2450 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 485 |
| `llamacpp-abuse` | 421 |
| `litellm-key-replay` | 375 |
| `docker-abuse` | 341 |
| `redis-exploit` | 269 |
| `ollama-abuse` | 245 |
| `jupyter-abuse` | 89 |
| `ollama-key-replay` | 72 |
| `php-nemesiis` | 69 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4069 |
| `mcp` | 922 |
| `llamacpp` | 807 |
| `litellm` | 591 |
| `vllm` | 507 |
| `docker` | 462 |
| `ollama` | 461 |
| `jupyter` | 296 |
| `redis` | 285 |
| `hfhub` | 201 |
| `php` | 191 |
| `ray` | 134 |
| `iis` | 76 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2241 |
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
| `chat` | 398 |
| `container_create` | 298 |


_Generated from first-party honeypot capture. CC BY 4.0._
