# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6647 attackers** · **1,418,598 hostile actions** · covering 77 day(s) through 2026-11-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 355 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 537 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13617 |
| `ssh-bruteforce` | 2065 |
| `ssh-exploit` | 1500 |
| `redis-exploit` | 1253 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 246 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 229 |
| `ollama-abuse` | 176 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3736 |
| `redis` | 1286 |
| `mcp` | 727 |
| `llamacpp` | 645 |
| `vllm` | 513 |
| `litellm` | 479 |
| `docker` | 400 |
| `jupyter` | 348 |
| `ollama` | 323 |
| `hfhub` | 277 |
| `php` | 216 |
| `ray` | 81 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2058 |
| `345gs5662d34` | 1109 |
| `admin` | 974 |
| `ubuntu` | 438 |
| `guest` | 248 |
| `ftpuser` | 242 |
| `user` | 226 |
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
| `123456` | 1070 |
| `123` | 656 |
| `1234` | 550 |
| `admin` | 428 |
| `12345678` | 420 |
| `12345` | 366 |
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
| `INFO` | 907 |
| `PING` | 727 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
