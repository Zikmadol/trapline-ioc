# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7368 attackers** · **1,914,982 hostile actions** · covering 100 day(s) through 2026-12-21

| signal | count |
|---|---|
| GPU / AI-hardware probing | 429 |
| Used a planted canary credential | 553 |
| Seen on more than one sensor | 398 |
| Stage-2 hosts named in payloads | 87 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14733 |
| `ssh-bruteforce` | 2490 |
| `ssh-exploit` | 1548 |
| `mcp-abuse` | 489 |
| `llamacpp-abuse` | 426 |
| `litellm-key-replay` | 382 |
| `docker-abuse` | 356 |
| `redis-exploit` | 297 |
| `ollama-abuse` | 253 |
| `php-nemesiis` | 91 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4117 |
| `mcp` | 938 |
| `llamacpp` | 828 |
| `litellm` | 607 |
| `vllm` | 519 |
| `docker` | 485 |
| `ollama` | 471 |
| `redis` | 315 |
| `jupyter` | 303 |
| `php` | 220 |
| `hfhub` | 204 |
| `ray` | 143 |
| `iis` | 98 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2283 |
| `345gs5662d34` | 1109 |
| `admin` | 1098 |
| `ubuntu` | 470 |
| `guest` | 299 |
| `ftpuser` | 295 |
| `user` | 236 |
| `ftp` | 207 |
| `config` | 191 |
| `test` | 180 |
| `george` | 171 |
| `bin` | 170 |
| `1234` | 168 |
| `anton` | 167 |
| `installer` | 167 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1188 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 703 |
| `1234` | 611 |
| `admin` | 534 |
| `12345678` | 476 |
| `12345` | 426 |
| `admin123` | 326 |
| `1` | 325 |
| `P@ssw0rd` | 308 |
| `1111` | 210 |
| `admin@123` | 195 |
| `abc123` | 191 |
| `abcd1234` | 191 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1719 |
| `cat` | 1456 |
| `echo` | 1450 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1257 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 918 |
| `chat` | 412 |
| `container_create` | 314 |


_Generated from first-party honeypot capture. CC BY 4.0._
