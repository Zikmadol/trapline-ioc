# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7210 attackers** · **1,517,883 hostile actions** · covering 83 day(s) through 2026-12-04

| signal | count |
|---|---|
| GPU / AI-hardware probing | 379 |
| Used a planted canary credential | 336 |
| Seen on more than one sensor | 583 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13747 |
| `ssh-bruteforce` | 2166 |
| `ssh-exploit` | 1511 |
| `redis-exploit` | 1426 |
| `mcp-abuse` | 403 |
| `llamacpp-abuse` | 315 |
| `litellm-key-replay` | 293 |
| `docker-abuse` | 259 |
| `ollama-abuse` | 192 |
| `jupyter-abuse` | 64 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3863 |
| `redis` | 1462 |
| `mcp` | 870 |
| `llamacpp` | 771 |
| `vllm` | 556 |
| `litellm` | 543 |
| `docker` | 435 |
| `jupyter` | 382 |
| `ollama` | 352 |
| `hfhub` | 297 |
| `php` | 237 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2140 |
| `345gs5662d34` | 1109 |
| `admin` | 1005 |
| `ubuntu` | 445 |
| `guest` | 258 |
| `ftpuser` | 257 |
| `user` | 231 |
| `test` | 181 |
| `ftp` | 167 |
| `config` | 152 |
| `deploy` | 135 |
| `george` | 135 |
| `bin` | 134 |
| `1234` | 131 |
| `anton` | 131 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1108 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 568 |
| `admin` | 454 |
| `12345678` | 434 |
| `12345` | 381 |
| `1` | 313 |
| `admin123` | 281 |
| `P@ssw0rd` | 270 |
| `password` | 180 |
| `1111` | 171 |
| `123456789` | 161 |
| `admin@123` | 158 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1667 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1413 |
| `crontab` | 1357 |
| `lscpu` | 1349 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1051 |
| `PING` | 864 |
| `canary_env` | 730 |


_Generated from first-party honeypot capture. CC BY 4.0._
