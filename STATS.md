# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7484 attackers** · **6,363,868 hostile actions** · covering 87 day(s) through 2026-12-08

| signal | count |
|---|---|
| GPU / AI-hardware probing | 389 |
| Used a planted canary credential | 362 |
| Seen on more than one sensor | 612 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14015 |
| `ssh-bruteforce` | 2199 |
| `ssh-exploit` | 1519 |
| `redis-exploit` | 1488 |
| `mcp-abuse` | 413 |
| `llamacpp-abuse` | 364 |
| `litellm-key-replay` | 329 |
| `docker-abuse` | 275 |
| `ollama-abuse` | 201 |
| `jupyter-abuse` | 68 |
| `litellm-abuse` | 48 |
| `vllm-abuse` | 47 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3917 |
| `redis` | 1528 |
| `mcp` | 935 |
| `llamacpp` | 866 |
| `litellm` | 617 |
| `vllm` | 596 |
| `docker` | 461 |
| `jupyter` | 427 |
| `ollama` | 369 |
| `hfhub` | 329 |
| `php` | 251 |
| `ray` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2157 |
| `345gs5662d34` | 1109 |
| `admin` | 1023 |
| `ubuntu` | 447 |
| `guest` | 266 |
| `ftpuser` | 266 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 175 |
| `config` | 160 |
| `george` | 142 |
| `bin` | 141 |
| `1234` | 139 |
| `anton` | 138 |
| `installer` | 138 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1125 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 679 |
| `1234` | 577 |
| `admin` | 469 |
| `12345678` | 444 |
| `12345` | 394 |
| `1` | 317 |
| `admin123` | 290 |
| `P@ssw0rd` | 281 |
| `password` | 183 |
| `1111` | 179 |
| `123456789` | 165 |
| `admin@123` | 165 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1682 |
| `cd` | 1441 |
| `cat` | 1434 |
| `echo` | 1419 |
| `crontab` | 1361 |
| `lscpu` | 1353 |
| `ls` | 1239 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1092 |
| `PING` | 897 |
| `canary_env` | 800 |


_Generated from first-party honeypot capture. CC BY 4.0._
