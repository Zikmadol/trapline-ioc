# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7742 attackers** · **6,592,325 hostile actions** · covering 91 day(s) through 2026-12-12

| signal | count |
|---|---|
| GPU / AI-hardware probing | 408 |
| Used a planted canary credential | 439 |
| Seen on more than one sensor | 519 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14395 |
| `ssh-bruteforce` | 2374 |
| `ssh-exploit` | 1534 |
| `redis-exploit` | 1362 |
| `mcp-abuse` | 428 |
| `llamacpp-abuse` | 387 |
| `litellm-key-replay` | 342 |
| `docker-abuse` | 301 |
| `ollama-abuse` | 215 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4060 |
| `redis` | 1408 |
| `mcp` | 944 |
| `llamacpp` | 871 |
| `litellm` | 636 |
| `vllm` | 576 |
| `docker` | 463 |
| `jupyter` | 404 |
| `ollama` | 372 |
| `hfhub` | 290 |
| `php` | 194 |
| `ray` | 117 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2199 |
| `345gs5662d34` | 1109 |
| `admin` | 1052 |
| `ubuntu` | 462 |
| `guest` | 280 |
| `ftpuser` | 276 |
| `user` | 233 |
| `ftp` | 187 |
| `test` | 180 |
| `config` | 171 |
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
| `123` | 699 |
| `1234` | 589 |
| `admin` | 492 |
| `12345678` | 455 |
| `12345` | 408 |
| `1` | 318 |
| `admin123` | 304 |
| `P@ssw0rd` | 292 |
| `1111` | 190 |
| `password` | 185 |
| `admin@123` | 176 |
| `abcd1234` | 172 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1698 |
| `cd` | 1444 |
| `cat` | 1442 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1246 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 956 |
| `canary_env` | 845 |
| `PING` | 819 |


_Generated from first-party honeypot capture. CC BY 4.0._
