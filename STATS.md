# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6729 attackers** · **1,420,923 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 356 |
| Used a planted canary credential | 289 |
| Seen on more than one sensor | 542 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13633 |
| `ssh-bruteforce` | 2097 |
| `ssh-exploit` | 1500 |
| `redis-exploit` | 1278 |
| `mcp-abuse` | 373 |
| `litellm-key-replay` | 251 |
| `docker-abuse` | 239 |
| `llamacpp-abuse` | 233 |
| `ollama-abuse` | 177 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3768 |
| `redis` | 1311 |
| `mcp` | 737 |
| `llamacpp` | 653 |
| `vllm` | 517 |
| `litellm` | 488 |
| `docker` | 406 |
| `jupyter` | 353 |
| `ollama` | 323 |
| `hfhub` | 280 |
| `php` | 220 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2084 |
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
| `123456` | 1077 |
| `123` | 658 |
| `1234` | 551 |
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
| `uname` | 1655 |
| `cd` | 1423 |
| `cat` | 1421 |
| `echo` | 1397 |
| `crontab` | 1353 |
| `lscpu` | 1345 |
| `ls` | 1234 |
| `free` | 1228 |
| `whoami` | 1226 |
| `df` | 1224 |
| `w` | 1223 |
| `top` | 1222 |
| `INFO` | 929 |
| `PING` | 749 |
| `canary_env` | 614 |


_Generated from first-party honeypot capture. CC BY 4.0._
