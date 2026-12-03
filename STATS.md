# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7128 attackers** · **1,475,005 hostile actions** · covering 82 day(s) through 2026-12-03

| signal | count |
|---|---|
| GPU / AI-hardware probing | 377 |
| Used a planted canary credential | 327 |
| Seen on more than one sensor | 574 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13720 |
| `ssh-bruteforce` | 2158 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1402 |
| `mcp-abuse` | 400 |
| `llamacpp-abuse` | 298 |
| `litellm-key-replay` | 282 |
| `docker-abuse` | 259 |
| `ollama-abuse` | 185 |
| `jupyter-abuse` | 65 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3848 |
| `redis` | 1438 |
| `mcp` | 851 |
| `llamacpp` | 749 |
| `vllm` | 551 |
| `litellm` | 529 |
| `docker` | 431 |
| `jupyter` | 376 |
| `ollama` | 339 |
| `hfhub` | 296 |
| `php` | 234 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2133 |
| `345gs5662d34` | 1109 |
| `admin` | 999 |
| `ubuntu` | 444 |
| `guest` | 256 |
| `ftpuser` | 254 |
| `user` | 231 |
| `test` | 180 |
| `ftp` | 165 |
| `config` | 150 |
| `deploy` | 134 |
| `george` | 133 |
| `bin` | 132 |
| `git` | 129 |
| `1234` | 129 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1104 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 565 |
| `admin` | 449 |
| `12345678` | 432 |
| `12345` | 379 |
| `1` | 312 |
| `admin123` | 278 |
| `P@ssw0rd` | 269 |
| `password` | 180 |
| `1111` | 169 |
| `123456789` | 161 |
| `admin@123` | 156 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1663 |
| `cd` | 1437 |
| `cat` | 1427 |
| `echo` | 1411 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1039 |
| `PING` | 851 |
| `canary_env` | 712 |


_Generated from first-party honeypot capture. CC BY 4.0._
