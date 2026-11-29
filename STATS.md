# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6746 attackers** · **1,425,293 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 356 |
| Used a planted canary credential | 289 |
| Seen on more than one sensor | 544 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13633 |
| `ssh-bruteforce` | 2104 |
| `ssh-exploit` | 1499 |
| `redis-exploit` | 1281 |
| `mcp-abuse` | 376 |
| `litellm-key-replay` | 252 |
| `docker-abuse` | 239 |
| `llamacpp-abuse` | 235 |
| `ollama-abuse` | 178 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3775 |
| `redis` | 1314 |
| `mcp` | 742 |
| `llamacpp` | 655 |
| `vllm` | 517 |
| `litellm` | 489 |
| `docker` | 407 |
| `jupyter` | 355 |
| `ollama` | 324 |
| `hfhub` | 280 |
| `php` | 221 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2090 |
| `345gs5662d34` | 1109 |
| `admin` | 978 |
| `ubuntu` | 441 |
| `guest` | 249 |
| `ftpuser` | 243 |
| `user` | 227 |
| `test` | 178 |
| `ftp` | 157 |
| `config` | 142 |
| `deploy` | 133 |
| `git` | 128 |
| `bin` | 125 |
| `george` | 125 |
| `administrator` | 122 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1078 |
| `123` | 658 |
| `1234` | 552 |
| `admin` | 432 |
| `12345678` | 422 |
| `12345` | 368 |
| `1` | 304 |
| `admin123` | 269 |
| `P@ssw0rd` | 260 |
| `password` | 177 |
| `1111` | 161 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1656 |
| `cd` | 1424 |
| `cat` | 1422 |
| `echo` | 1399 |
| `crontab` | 1354 |
| `lscpu` | 1346 |
| `ls` | 1235 |
| `free` | 1229 |
| `whoami` | 1227 |
| `df` | 1225 |
| `w` | 1224 |
| `top` | 1223 |
| `INFO` | 932 |
| `PING` | 751 |
| `canary_env` | 619 |


_Generated from first-party honeypot capture. CC BY 4.0._
