# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7761 attackers** · **7,448,323 hostile actions** · covering 92 day(s) through 2026-12-13

| signal | count |
|---|---|
| GPU / AI-hardware probing | 408 |
| Used a planted canary credential | 442 |
| Seen on more than one sensor | 522 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14403 |
| `ssh-bruteforce` | 2377 |
| `ssh-exploit` | 1534 |
| `redis-exploit` | 1366 |
| `mcp-abuse` | 430 |
| `llamacpp-abuse` | 388 |
| `litellm-key-replay` | 344 |
| `docker-abuse` | 301 |
| `ollama-abuse` | 215 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4065 |
| `redis` | 1413 |
| `mcp` | 946 |
| `llamacpp` | 872 |
| `litellm` | 640 |
| `vllm` | 576 |
| `docker` | 464 |
| `jupyter` | 406 |
| `ollama` | 372 |
| `hfhub` | 290 |
| `php` | 200 |
| `ray` | 117 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2203 |
| `345gs5662d34` | 1109 |
| `admin` | 1053 |
| `ubuntu` | 463 |
| `guest` | 281 |
| `ftpuser` | 276 |
| `user` | 233 |
| `ftp` | 187 |
| `test` | 181 |
| `config` | 172 |
| `george` | 153 |
| `bin` | 152 |
| `1234` | 150 |
| `anton` | 149 |
| `installer` | 149 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1155 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 590 |
| `admin` | 494 |
| `12345678` | 455 |
| `12345` | 408 |
| `1` | 318 |
| `admin123` | 305 |
| `P@ssw0rd` | 292 |
| `1111` | 190 |
| `password` | 185 |
| `admin@123` | 176 |
| `abcd1234` | 173 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1698 |
| `cd` | 1444 |
| `cat` | 1443 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1247 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 959 |
| `canary_env` | 847 |
| `PING` | 823 |


_Generated from first-party honeypot capture. CC BY 4.0._
