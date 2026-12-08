# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7500 attackers** · **6,376,151 hostile actions** · covering 87 day(s) through 2026-12-08

| signal | count |
|---|---|
| GPU / AI-hardware probing | 389 |
| Used a planted canary credential | 363 |
| Seen on more than one sensor | 615 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14047 |
| `ssh-bruteforce` | 2202 |
| `ssh-exploit` | 1519 |
| `redis-exploit` | 1488 |
| `mcp-abuse` | 415 |
| `llamacpp-abuse` | 365 |
| `litellm-key-replay` | 330 |
| `docker-abuse` | 280 |
| `ollama-abuse` | 204 |
| `jupyter-abuse` | 68 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3921 |
| `redis` | 1528 |
| `mcp` | 938 |
| `llamacpp` | 869 |
| `litellm` | 619 |
| `vllm` | 598 |
| `docker` | 466 |
| `jupyter` | 429 |
| `ollama` | 372 |
| `hfhub` | 332 |
| `php` | 253 |
| `ray` | 94 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2158 |
| `345gs5662d34` | 1109 |
| `admin` | 1026 |
| `ubuntu` | 447 |
| `guest` | 267 |
| `ftpuser` | 266 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 176 |
| `config` | 161 |
| `george` | 143 |
| `bin` | 142 |
| `1234` | 140 |
| `anton` | 139 |
| `installer` | 139 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1127 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 679 |
| `1234` | 578 |
| `admin` | 472 |
| `12345678` | 445 |
| `12345` | 395 |
| `1` | 317 |
| `admin123` | 291 |
| `P@ssw0rd` | 282 |
| `password` | 183 |
| `1111` | 180 |
| `admin@123` | 166 |
| `123456789` | 165 |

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
| `canary_env` | 803 |


_Generated from first-party honeypot capture. CC BY 4.0._
