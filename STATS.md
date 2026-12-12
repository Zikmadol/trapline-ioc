# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7674 attackers** · **6,582,624 hostile actions** · covering 91 day(s) through 2026-12-12

| signal | count |
|---|---|
| GPU / AI-hardware probing | 405 |
| Used a planted canary credential | 425 |
| Seen on more than one sensor | 508 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14373 |
| `ssh-bruteforce` | 2367 |
| `ssh-exploit` | 1532 |
| `redis-exploit` | 1347 |
| `mcp-abuse` | 427 |
| `llamacpp-abuse` | 383 |
| `litellm-key-replay` | 337 |
| `docker-abuse` | 298 |
| `ollama-abuse` | 212 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4048 |
| `redis` | 1392 |
| `mcp` | 939 |
| `llamacpp` | 860 |
| `litellm` | 629 |
| `vllm` | 572 |
| `docker` | 456 |
| `jupyter` | 400 |
| `ollama` | 368 |
| `hfhub` | 288 |
| `php` | 182 |
| `ray` | 114 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2193 |
| `345gs5662d34` | 1109 |
| `admin` | 1048 |
| `ubuntu` | 462 |
| `guest` | 277 |
| `ftpuser` | 274 |
| `user` | 232 |
| `ftp` | 185 |
| `test` | 180 |
| `config` | 169 |
| `george` | 151 |
| `bin` | 150 |
| `1234` | 148 |
| `anton` | 147 |
| `installer` | 147 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1149 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 698 |
| `1234` | 586 |
| `admin` | 489 |
| `12345678` | 452 |
| `12345` | 405 |
| `1` | 317 |
| `admin123` | 302 |
| `P@ssw0rd` | 290 |
| `1111` | 187 |
| `password` | 185 |
| `admin@123` | 174 |
| `abcd1234` | 170 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1696 |
| `cd` | 1444 |
| `cat` | 1441 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1245 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 944 |
| `canary_env` | 840 |
| `PING` | 809 |


_Generated from first-party honeypot capture. CC BY 4.0._
