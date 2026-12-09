# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7541 attackers** · **6,411,065 hostile actions** · covering 88 day(s) through 2026-12-09

| signal | count |
|---|---|
| GPU / AI-hardware probing | 395 |
| Used a planted canary credential | 366 |
| Seen on more than one sensor | 628 |
| Stage-2 hosts named in payloads | 88 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14074 |
| `ssh-bruteforce` | 2206 |
| `ssh-exploit` | 1524 |
| `redis-exploit` | 1501 |
| `mcp-abuse` | 416 |
| `llamacpp-abuse` | 364 |
| `litellm-key-replay` | 331 |
| `docker-abuse` | 287 |
| `ollama-abuse` | 205 |
| `jupyter-abuse` | 69 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3937 |
| `redis` | 1542 |
| `mcp` | 951 |
| `llamacpp` | 875 |
| `litellm` | 626 |
| `vllm` | 612 |
| `docker` | 476 |
| `jupyter` | 437 |
| `ollama` | 377 |
| `hfhub` | 338 |
| `php` | 259 |
| `ray` | 98 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2163 |
| `345gs5662d34` | 1109 |
| `admin` | 1030 |
| `ubuntu` | 449 |
| `guest` | 268 |
| `ftpuser` | 267 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 177 |
| `config` | 162 |
| `george` | 145 |
| `bin` | 143 |
| `1234` | 141 |
| `anton` | 140 |
| `installer` | 140 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1127 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 679 |
| `1234` | 578 |
| `admin` | 474 |
| `12345678` | 445 |
| `12345` | 395 |
| `1` | 317 |
| `admin123` | 293 |
| `P@ssw0rd` | 283 |
| `password` | 183 |
| `1111` | 180 |
| `admin@123` | 167 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1687 |
| `cd` | 1442 |
| `cat` | 1437 |
| `echo` | 1423 |
| `crontab` | 1363 |
| `lscpu` | 1355 |
| `ls` | 1241 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1100 |
| `PING` | 906 |
| `canary_env` | 806 |


_Generated from first-party honeypot capture. CC BY 4.0._
