# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6874 attackers** · **1,449,941 hostile actions** · covering 79 day(s) through 2026-11-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 364 |
| Used a planted canary credential | 292 |
| Seen on more than one sensor | 554 |
| Stage-2 hosts named in payloads | 77 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13647 |
| `ssh-bruteforce` | 2139 |
| `ssh-exploit` | 1503 |
| `redis-exploit` | 1319 |
| `mcp-abuse` | 384 |
| `litellm-key-replay` | 258 |
| `llamacpp-abuse` | 257 |
| `docker-abuse` | 245 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3818 |
| `redis` | 1353 |
| `mcp` | 774 |
| `llamacpp` | 684 |
| `vllm` | 525 |
| `litellm` | 496 |
| `docker` | 414 |
| `jupyter` | 357 |
| `ollama` | 328 |
| `hfhub` | 284 |
| `php` | 225 |
| `ray` | 84 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2126 |
| `345gs5662d34` | 1109 |
| `admin` | 983 |
| `ubuntu` | 441 |
| `guest` | 251 |
| `ftpuser` | 245 |
| `user` | 229 |
| `test` | 179 |
| `ftp` | 158 |
| `config` | 144 |
| `deploy` | 133 |
| `git` | 128 |
| `george` | 127 |
| `bin` | 126 |
| `1234` | 123 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1089 |
| `123` | 668 |
| `1234` | 554 |
| `admin` | 436 |
| `12345678` | 424 |
| `12345` | 370 |
| `1` | 305 |
| `admin123` | 270 |
| `P@ssw0rd` | 261 |
| `password` | 178 |
| `1111` | 162 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1660 |
| `cd` | 1436 |
| `cat` | 1426 |
| `echo` | 1411 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 969 |
| `PING` | 787 |
| `canary_env` | 651 |


_Generated from first-party honeypot capture. CC BY 4.0._
