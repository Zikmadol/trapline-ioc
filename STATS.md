# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6703 attackers** · **1,420,346 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 355 |
| Used a planted canary credential | 287 |
| Seen on more than one sensor | 541 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13628 |
| `ssh-bruteforce` | 2089 |
| `ssh-exploit` | 1499 |
| `redis-exploit` | 1274 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 249 |
| `docker-abuse` | 238 |
| `llamacpp-abuse` | 230 |
| `ollama-abuse` | 177 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 41 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3759 |
| `redis` | 1307 |
| `mcp` | 730 |
| `llamacpp` | 649 |
| `vllm` | 516 |
| `litellm` | 485 |
| `docker` | 404 |
| `jupyter` | 352 |
| `ollama` | 323 |
| `hfhub` | 280 |
| `php` | 220 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2077 |
| `345gs5662d34` | 1109 |
| `admin` | 978 |
| `ubuntu` | 439 |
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
| `123456` | 1074 |
| `123` | 657 |
| `1234` | 551 |
| `admin` | 432 |
| `12345678` | 422 |
| `12345` | 368 |
| `1` | 304 |
| `admin123` | 270 |
| `P@ssw0rd` | 260 |
| `password` | 176 |
| `1111` | 161 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1655 |
| `cat` | 1421 |
| `cd` | 1421 |
| `echo` | 1395 |
| `crontab` | 1353 |
| `lscpu` | 1345 |
| `ls` | 1234 |
| `free` | 1228 |
| `whoami` | 1226 |
| `df` | 1224 |
| `w` | 1223 |
| `top` | 1222 |
| `INFO` | 925 |
| `PING` | 745 |
| `canary_env` | 607 |


_Generated from first-party honeypot capture. CC BY 4.0._
