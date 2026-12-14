# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7812 attackers** · **8,811,551 hostile actions** · covering 93 day(s) through 2026-12-14

| signal | count |
|---|---|
| GPU / AI-hardware probing | 413 |
| Used a planted canary credential | 443 |
| Seen on more than one sensor | 526 |
| Stage-2 hosts named in payloads | 98 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14414 |
| `ssh-bruteforce` | 2386 |
| `ssh-exploit` | 1537 |
| `redis-exploit` | 1377 |
| `mcp-abuse` | 433 |
| `llamacpp-abuse` | 393 |
| `litellm-key-replay` | 344 |
| `docker-abuse` | 308 |
| `ollama-abuse` | 219 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4077 |
| `redis` | 1425 |
| `mcp` | 953 |
| `llamacpp` | 880 |
| `litellm` | 646 |
| `vllm` | 580 |
| `docker` | 472 |
| `jupyter` | 409 |
| `ollama` | 380 |
| `hfhub` | 291 |
| `php` | 207 |
| `ray` | 119 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2208 |
| `345gs5662d34` | 1109 |
| `admin` | 1058 |
| `ubuntu` | 464 |
| `guest` | 284 |
| `ftpuser` | 279 |
| `user` | 233 |
| `ftp` | 190 |
| `test` | 181 |
| `config` | 175 |
| `george` | 156 |
| `bin` | 155 |
| `1234` | 153 |
| `anton` | 152 |
| `installer` | 152 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1160 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 593 |
| `admin` | 497 |
| `12345678` | 458 |
| `12345` | 411 |
| `1` | 320 |
| `admin123` | 308 |
| `P@ssw0rd` | 295 |
| `1111` | 193 |
| `password` | 185 |
| `admin@123` | 179 |
| `abcd1234` | 176 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1700 |
| `cat` | 1444 |
| `cd` | 1444 |
| `echo` | 1431 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1248 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 968 |
| `canary_env` | 857 |
| `PING` | 832 |


_Generated from first-party honeypot capture. CC BY 4.0._
