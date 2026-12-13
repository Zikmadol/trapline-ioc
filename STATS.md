# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7806 attackers** · **8,809,291 hostile actions** · covering 92 day(s) through 2026-12-13

| signal | count |
|---|---|
| GPU / AI-hardware probing | 412 |
| Used a planted canary credential | 443 |
| Seen on more than one sensor | 526 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14412 |
| `ssh-bruteforce` | 2384 |
| `ssh-exploit` | 1536 |
| `redis-exploit` | 1377 |
| `mcp-abuse` | 433 |
| `llamacpp-abuse` | 393 |
| `litellm-key-replay` | 344 |
| `docker-abuse` | 307 |
| `ollama-abuse` | 218 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4074 |
| `redis` | 1425 |
| `mcp` | 953 |
| `llamacpp` | 880 |
| `litellm` | 646 |
| `vllm` | 580 |
| `docker` | 471 |
| `jupyter` | 409 |
| `ollama` | 379 |
| `hfhub` | 291 |
| `php` | 207 |
| `ray` | 119 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2207 |
| `345gs5662d34` | 1109 |
| `admin` | 1057 |
| `ubuntu` | 464 |
| `guest` | 283 |
| `ftpuser` | 278 |
| `user` | 233 |
| `ftp` | 189 |
| `test` | 181 |
| `config` | 174 |
| `george` | 155 |
| `bin` | 154 |
| `1234` | 152 |
| `anton` | 151 |
| `installer` | 151 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1159 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 592 |
| `admin` | 496 |
| `12345678` | 457 |
| `12345` | 410 |
| `1` | 320 |
| `admin123` | 307 |
| `P@ssw0rd` | 294 |
| `1111` | 192 |
| `password` | 185 |
| `admin@123` | 178 |
| `abcd1234` | 175 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1699 |
| `cd` | 1444 |
| `cat` | 1443 |
| `echo` | 1430 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1247 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 968 |
| `canary_env` | 857 |
| `PING` | 832 |


_Generated from first-party honeypot capture. CC BY 4.0._
