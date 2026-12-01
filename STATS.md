# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6989 attackers** · **1,466,600 hostile actions** · covering 80 day(s) through 2026-12-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 370 |
| Used a planted canary credential | 300 |
| Seen on more than one sensor | 557 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13683 |
| `ssh-bruteforce` | 2146 |
| `ssh-exploit` | 1506 |
| `redis-exploit` | 1363 |
| `mcp-abuse` | 394 |
| `llamacpp-abuse` | 275 |
| `litellm-key-replay` | 269 |
| `docker-abuse` | 251 |
| `ollama-abuse` | 182 |
| `jupyter-abuse` | 64 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3830 |
| `redis` | 1398 |
| `mcp` | 805 |
| `llamacpp` | 706 |
| `vllm` | 536 |
| `litellm` | 507 |
| `docker` | 421 |
| `jupyter` | 367 |
| `ollama` | 333 |
| `hfhub` | 285 |
| `php` | 227 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2129 |
| `345gs5662d34` | 1109 |
| `admin` | 991 |
| `ubuntu` | 443 |
| `guest` | 253 |
| `ftpuser` | 248 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 160 |
| `config` | 146 |
| `deploy` | 134 |
| `george` | 129 |
| `git` | 128 |
| `bin` | 128 |
| `1234` | 125 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1094 |
| `123` | 671 |
| `1234` | 560 |
| `admin` | 440 |
| `12345678` | 427 |
| `12345` | 374 |
| `1` | 307 |
| `admin123` | 274 |
| `P@ssw0rd` | 263 |
| `password` | 179 |
| `1111` | 164 |
| `123456789` | 161 |
| `admin@123` | 152 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1661 |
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
| `INFO` | 1008 |
| `PING` | 820 |
| `canary_env` | 679 |


_Generated from first-party honeypot capture. CC BY 4.0._
