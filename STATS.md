# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7296 attackers** · **1,907,071 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 427 |
| Used a planted canary credential | 551 |
| Seen on more than one sensor | 393 |
| Stage-2 hosts named in payloads | 84 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14717 |
| `ssh-bruteforce` | 2469 |
| `ssh-exploit` | 1547 |
| `mcp-abuse` | 486 |
| `llamacpp-abuse` | 425 |
| `litellm-key-replay` | 379 |
| `docker-abuse` | 346 |
| `redis-exploit` | 285 |
| `ollama-abuse` | 249 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 83 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4090 |
| `mcp` | 930 |
| `llamacpp` | 821 |
| `litellm` | 601 |
| `vllm` | 514 |
| `docker` | 469 |
| `ollama` | 468 |
| `redis` | 302 |
| `jupyter` | 300 |
| `php` | 209 |
| `hfhub` | 204 |
| `ray` | 138 |
| `iis` | 91 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2256 |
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
| `12345678` | 473 |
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
| `uname` | 1714 |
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
| `canary_env` | 909 |
| `chat` | 406 |
| `container_create` | 303 |


_Generated from first-party honeypot capture. CC BY 4.0._
