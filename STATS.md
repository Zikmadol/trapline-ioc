# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7637 attackers** · **6,577,833 hostile actions** · covering 90 day(s) through 2026-12-11

| signal | count |
|---|---|
| GPU / AI-hardware probing | 404 |
| Used a planted canary credential | 418 |
| Seen on more than one sensor | 506 |
| Stage-2 hosts named in payloads | 94 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14353 |
| `ssh-bruteforce` | 2363 |
| `ssh-exploit` | 1530 |
| `redis-exploit` | 1343 |
| `mcp-abuse` | 424 |
| `llamacpp-abuse` | 378 |
| `litellm-key-replay` | 336 |
| `docker-abuse` | 296 |
| `ollama-abuse` | 212 |
| `jupyter-abuse` | 75 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 48 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4040 |
| `redis` | 1388 |
| `mcp` | 931 |
| `llamacpp` | 851 |
| `litellm` | 626 |
| `vllm` | 571 |
| `docker` | 452 |
| `jupyter` | 398 |
| `ollama` | 367 |
| `hfhub` | 286 |
| `php` | 174 |
| `ray` | 113 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2189 |
| `345gs5662d34` | 1109 |
| `admin` | 1047 |
| `ubuntu` | 461 |
| `guest` | 276 |
| `ftpuser` | 273 |
| `user` | 232 |
| `ftp` | 184 |
| `test` | 180 |
| `config` | 168 |
| `george` | 150 |
| `bin` | 149 |
| `1234` | 147 |
| `anton` | 146 |
| `installer` | 146 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1148 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 697 |
| `1234` | 585 |
| `admin` | 488 |
| `12345678` | 451 |
| `12345` | 404 |
| `1` | 317 |
| `admin123` | 301 |
| `P@ssw0rd` | 289 |
| `1111` | 186 |
| `password` | 185 |
| `admin@123` | 173 |
| `abcd1234` | 169 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1696 |
| `cd` | 1443 |
| `cat` | 1441 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1357 |
| `ls` | 1244 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 941 |
| `canary_env` | 832 |
| `PING` | 807 |


_Generated from first-party honeypot capture. CC BY 4.0._
