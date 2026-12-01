# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7024 attackers** · **1,467,408 hostile actions** · covering 80 day(s) through 2026-12-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 371 |
| Used a planted canary credential | 303 |
| Seen on more than one sensor | 562 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13687 |
| `ssh-bruteforce` | 2149 |
| `ssh-exploit` | 1506 |
| `redis-exploit` | 1379 |
| `mcp-abuse` | 394 |
| `llamacpp-abuse` | 280 |
| `litellm-key-replay` | 270 |
| `docker-abuse` | 254 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 64 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 38 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3836 |
| `redis` | 1415 |
| `mcp` | 813 |
| `llamacpp` | 716 |
| `vllm` | 542 |
| `litellm` | 510 |
| `docker` | 425 |
| `jupyter` | 369 |
| `ollama` | 335 |
| `hfhub` | 287 |
| `php` | 229 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2130 |
| `345gs5662d34` | 1109 |
| `admin` | 992 |
| `ubuntu` | 443 |
| `guest` | 254 |
| `ftpuser` | 249 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 161 |
| `config` | 147 |
| `deploy` | 134 |
| `george` | 130 |
| `bin` | 129 |
| `git` | 128 |
| `1234` | 126 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1096 |
| `123` | 671 |
| `1234` | 561 |
| `admin` | 441 |
| `12345678` | 428 |
| `12345` | 375 |
| `1` | 308 |
| `admin123` | 275 |
| `P@ssw0rd` | 264 |
| `password` | 179 |
| `1111` | 165 |
| `123456789` | 161 |
| `admin@123` | 153 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1662 |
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
| `INFO` | 1023 |
| `PING` | 835 |
| `canary_env` | 687 |


_Generated from first-party honeypot capture. CC BY 4.0._
