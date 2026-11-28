# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6641 attackers** · **1,418,301 hostile actions** · covering 77 day(s) through 2026-11-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 355 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 536 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13617 |
| `ssh-bruteforce` | 2061 |
| `ssh-exploit` | 1501 |
| `redis-exploit` | 1252 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 245 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 229 |
| `ollama-abuse` | 175 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3733 |
| `redis` | 1285 |
| `mcp` | 727 |
| `llamacpp` | 645 |
| `vllm` | 513 |
| `litellm` | 478 |
| `docker` | 400 |
| `jupyter` | 348 |
| `ollama` | 322 |
| `hfhub` | 277 |
| `php` | 215 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2055 |
| `345gs5662d34` | 1109 |
| `admin` | 973 |
| `ubuntu` | 438 |
| `guest` | 247 |
| `ftpuser` | 241 |
| `user` | 226 |
| `test` | 178 |
| `ftp` | 155 |
| `config` | 140 |
| `deploy` | 133 |
| `git` | 128 |
| `bin` | 123 |
| `george` | 123 |
| `administrator` | 122 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1069 |
| `123` | 656 |
| `1234` | 549 |
| `admin` | 427 |
| `12345678` | 419 |
| `12345` | 365 |
| `1` | 304 |
| `admin123` | 268 |
| `P@ssw0rd` | 259 |
| `password` | 177 |
| `1111` | 159 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1653 |
| `cat` | 1420 |
| `cd` | 1414 |
| `echo` | 1388 |
| `crontab` | 1353 |
| `lscpu` | 1345 |
| `ls` | 1234 |
| `free` | 1228 |
| `whoami` | 1226 |
| `df` | 1224 |
| `w` | 1223 |
| `top` | 1222 |
| `INFO` | 906 |
| `PING` | 726 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
