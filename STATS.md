# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7095 attackers** · **1,898,630 hostile actions** · covering 98 day(s) through 2026-12-19

| signal | count |
|---|---|
| GPU / AI-hardware probing | 425 |
| Used a planted canary credential | 525 |
| Seen on more than one sensor | 373 |
| Stage-2 hosts named in payloads | 77 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14678 |
| `ssh-bruteforce` | 2445 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 485 |
| `llamacpp-abuse` | 419 |
| `litellm-key-replay` | 371 |
| `docker-abuse` | 342 |
| `redis-exploit` | 258 |
| `ollama-abuse` | 242 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 62 |
| `litellm-abuse` | 56 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4058 |
| `mcp` | 915 |
| `llamacpp` | 799 |
| `litellm` | 584 |
| `vllm` | 499 |
| `docker` | 459 |
| `ollama` | 402 |
| `jupyter` | 286 |
| `redis` | 273 |
| `hfhub` | 195 |
| `php` | 181 |
| `ray` | 132 |
| `iis` | 63 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2237 |
| `345gs5662d34` | 1109 |
| `admin` | 1079 |
| `ubuntu` | 468 |
| `guest` | 295 |
| `ftpuser` | 291 |
| `user` | 234 |
| `ftp` | 203 |
| `config` | 187 |
| `test` | 180 |
| `george` | 167 |
| `bin` | 166 |
| `1234` | 164 |
| `anton` | 163 |
| `installer` | 163 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1179 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 607 |
| `admin` | 524 |
| `12345678` | 470 |
| `12345` | 422 |
| `1` | 324 |
| `admin123` | 322 |
| `P@ssw0rd` | 306 |
| `1111` | 206 |
| `admin@123` | 191 |
| `password` | 188 |
| `abc123` | 187 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1711 |
| `cat` | 1449 |
| `cd` | 1445 |
| `echo` | 1441 |
| `crontab` | 1369 |
| `lscpu` | 1362 |
| `ls` | 1253 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 905 |
| `chat` | 356 |
| `container_create` | 297 |


_Generated from first-party honeypot capture. CC BY 4.0._
