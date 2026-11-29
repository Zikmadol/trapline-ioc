# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6660 attackers** · **1,418,955 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 355 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 539 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13621 |
| `ssh-bruteforce` | 2071 |
| `ssh-exploit` | 1498 |
| `redis-exploit` | 1259 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 248 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 229 |
| `ollama-abuse` | 177 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3740 |
| `redis` | 1292 |
| `mcp` | 728 |
| `llamacpp` | 647 |
| `vllm` | 514 |
| `litellm` | 482 |
| `docker` | 402 |
| `jupyter` | 349 |
| `ollama` | 323 |
| `hfhub` | 279 |
| `php` | 217 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2062 |
| `345gs5662d34` | 1109 |
| `admin` | 975 |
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
| `123456` | 1072 |
| `123` | 656 |
| `1234` | 550 |
| `admin` | 428 |
| `12345678` | 420 |
| `12345` | 367 |
| `1` | 304 |
| `admin123` | 269 |
| `P@ssw0rd` | 259 |
| `password` | 177 |
| `1111` | 160 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1654 |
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
| `INFO` | 912 |
| `PING` | 732 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
