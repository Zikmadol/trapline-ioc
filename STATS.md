# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7109 attackers** · **1,899,211 hostile actions** · covering 98 day(s) through 2026-12-19

| signal | count |
|---|---|
| GPU / AI-hardware probing | 425 |
| Used a planted canary credential | 527 |
| Seen on more than one sensor | 377 |
| Stage-2 hosts named in payloads | 77 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14687 |
| `ssh-bruteforce` | 2447 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 485 |
| `llamacpp-abuse` | 420 |
| `litellm-key-replay` | 372 |
| `docker-abuse` | 343 |
| `redis-exploit` | 261 |
| `ollama-abuse` | 242 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 63 |
| `litellm-abuse` | 56 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4063 |
| `mcp` | 917 |
| `llamacpp` | 802 |
| `litellm` | 585 |
| `vllm` | 500 |
| `docker` | 461 |
| `ollama` | 403 |
| `jupyter` | 288 |
| `redis` | 277 |
| `hfhub` | 197 |
| `php` | 183 |
| `ray` | 132 |
| `iis` | 69 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2239 |
| `345gs5662d34` | 1109 |
| `admin` | 1081 |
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
| `1` | 324 |
| `admin123` | 323 |
| `P@ssw0rd` | 307 |
| `1111` | 207 |
| `admin@123` | 192 |
| `password` | 188 |
| `abc123` | 188 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1711 |
| `cat` | 1449 |
| `cd` | 1445 |
| `echo` | 1442 |
| `crontab` | 1369 |
| `lscpu` | 1362 |
| `ls` | 1253 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 905 |
| `chat` | 358 |
| `container_create` | 298 |


_Generated from first-party honeypot capture. CC BY 4.0._
