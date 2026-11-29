# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6777 attackers** · **1,426,753 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 356 |
| Used a planted canary credential | 289 |
| Seen on more than one sensor | 546 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13633 |
| `ssh-bruteforce` | 2113 |
| `ssh-exploit` | 1501 |
| `redis-exploit` | 1290 |
| `mcp-abuse` | 378 |
| `litellm-key-replay` | 253 |
| `llamacpp-abuse` | 240 |
| `docker-abuse` | 239 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3787 |
| `redis` | 1323 |
| `mcp` | 750 |
| `llamacpp` | 661 |
| `vllm` | 520 |
| `litellm` | 490 |
| `docker` | 408 |
| `jupyter` | 355 |
| `ollama` | 326 |
| `hfhub` | 280 |
| `php` | 221 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2101 |
| `345gs5662d34` | 1109 |
| `admin` | 981 |
| `ubuntu` | 441 |
| `guest` | 250 |
| `ftpuser` | 244 |
| `user` | 229 |
| `test` | 178 |
| `ftp` | 158 |
| `config` | 144 |
| `deploy` | 133 |
| `git` | 128 |
| `bin` | 126 |
| `george` | 126 |
| `1234` | 123 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1082 |
| `123` | 659 |
| `1234` | 553 |
| `admin` | 433 |
| `12345678` | 423 |
| `12345` | 369 |
| `1` | 304 |
| `admin123` | 271 |
| `P@ssw0rd` | 261 |
| `password` | 175 |
| `1111` | 162 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1657 |
| `cd` | 1427 |
| `cat` | 1424 |
| `echo` | 1402 |
| `crontab` | 1354 |
| `lscpu` | 1346 |
| `ls` | 1235 |
| `free` | 1229 |
| `whoami` | 1227 |
| `df` | 1225 |
| `w` | 1224 |
| `top` | 1223 |
| `INFO` | 941 |
| `PING` | 760 |
| `canary_env` | 627 |


_Generated from first-party honeypot capture. CC BY 4.0._
