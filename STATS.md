# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6605 attackers** · **1,411,630 hostile actions** · covering 77 day(s) through 2026-11-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 353 |
| Used a planted canary credential | 278 |
| Seen on more than one sensor | 534 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13615 |
| `ssh-bruteforce` | 2046 |
| `ssh-exploit` | 1498 |
| `redis-exploit` | 1241 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 242 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 229 |
| `ollama-abuse` | 173 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3714 |
| `redis` | 1274 |
| `mcp` | 726 |
| `llamacpp` | 643 |
| `vllm` | 511 |
| `litellm` | 474 |
| `docker` | 399 |
| `jupyter` | 346 |
| `ollama` | 318 |
| `hfhub` | 276 |
| `php` | 214 |
| `ray` | 80 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2038 |
| `345gs5662d34` | 1109 |
| `admin` | 972 |
| `ubuntu` | 437 |
| `guest` | 247 |
| `ftpuser` | 241 |
| `user` | 227 |
| `test` | 177 |
| `ftp` | 155 |
| `config` | 140 |
| `deploy` | 132 |
| `git` | 128 |
| `bin` | 123 |
| `george` | 123 |
| `administrator` | 121 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1067 |
| `123` | 651 |
| `1234` | 548 |
| `admin` | 427 |
| `12345678` | 418 |
| `12345` | 363 |
| `1` | 303 |
| `admin123` | 268 |
| `P@ssw0rd` | 259 |
| `password` | 178 |
| `1111` | 158 |
| `123456789` | 154 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1650 |
| `cat` | 1418 |
| `cd` | 1410 |
| `echo` | 1384 |
| `crontab` | 1351 |
| `lscpu` | 1343 |
| `ls` | 1232 |
| `free` | 1226 |
| `whoami` | 1224 |
| `df` | 1222 |
| `w` | 1221 |
| `top` | 1220 |
| `INFO` | 895 |
| `PING` | 717 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
