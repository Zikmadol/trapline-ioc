# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6681 attackers** · **1,419,711 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 355 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 540 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13621 |
| `ssh-bruteforce` | 2084 |
| `ssh-exploit` | 1498 |
| `redis-exploit` | 1264 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 249 |
| `docker-abuse` | 238 |
| `llamacpp-abuse` | 230 |
| `ollama-abuse` | 177 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3753 |
| `redis` | 1297 |
| `mcp` | 730 |
| `llamacpp` | 648 |
| `vllm` | 515 |
| `litellm` | 483 |
| `docker` | 403 |
| `jupyter` | 350 |
| `ollama` | 323 |
| `hfhub` | 280 |
| `php` | 218 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2074 |
| `345gs5662d34` | 1109 |
| `admin` | 977 |
| `ubuntu` | 438 |
| `guest` | 248 |
| `ftpuser` | 242 |
| `user` | 227 |
| `test` | 178 |
| `ftp` | 156 |
| `config` | 141 |
| `deploy` | 133 |
| `git` | 128 |
| `bin` | 124 |
| `george` | 124 |
| `administrator` | 122 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1073 |
| `123` | 656 |
| `1234` | 550 |
| `admin` | 431 |
| `12345678` | 420 |
| `12345` | 367 |
| `1` | 304 |
| `admin123` | 269 |
| `P@ssw0rd` | 259 |
| `password` | 176 |
| `1111` | 160 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1655 |
| `cat` | 1420 |
| `cd` | 1416 |
| `echo` | 1390 |
| `crontab` | 1353 |
| `lscpu` | 1345 |
| `ls` | 1234 |
| `free` | 1228 |
| `whoami` | 1226 |
| `df` | 1224 |
| `w` | 1223 |
| `top` | 1222 |
| `INFO` | 917 |
| `PING` | 738 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
