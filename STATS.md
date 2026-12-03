# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7158 attackers** · **1,476,362 hostile actions** · covering 82 day(s) through 2026-12-03

| signal | count |
|---|---|
| GPU / AI-hardware probing | 377 |
| Used a planted canary credential | 329 |
| Seen on more than one sensor | 577 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13724 |
| `ssh-bruteforce` | 2161 |
| `ssh-exploit` | 1510 |
| `redis-exploit` | 1412 |
| `mcp-abuse` | 401 |
| `llamacpp-abuse` | 304 |
| `litellm-key-replay` | 284 |
| `docker-abuse` | 259 |
| `ollama-abuse` | 188 |
| `jupyter-abuse` | 65 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3854 |
| `redis` | 1448 |
| `mcp` | 858 |
| `llamacpp` | 756 |
| `vllm` | 554 |
| `litellm` | 532 |
| `docker` | 433 |
| `jupyter` | 377 |
| `ollama` | 345 |
| `hfhub` | 297 |
| `php` | 235 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2135 |
| `345gs5662d34` | 1109 |
| `admin` | 1001 |
| `ubuntu` | 445 |
| `guest` | 256 |
| `ftpuser` | 254 |
| `user` | 231 |
| `test` | 180 |
| `ftp` | 165 |
| `config` | 150 |
| `deploy` | 134 |
| `george` | 133 |
| `bin` | 132 |
| `1234` | 129 |
| `anton` | 129 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1105 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 565 |
| `admin` | 450 |
| `12345678` | 432 |
| `12345` | 379 |
| `1` | 312 |
| `admin123` | 279 |
| `P@ssw0rd` | 269 |
| `password` | 180 |
| `1111` | 169 |
| `123456789` | 161 |
| `admin@123` | 156 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1666 |
| `cd` | 1438 |
| `cat` | 1429 |
| `echo` | 1412 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1044 |
| `PING` | 856 |
| `canary_env` | 718 |


_Generated from first-party honeypot capture. CC BY 4.0._
