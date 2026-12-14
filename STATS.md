# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6648 attackers** · **1,852,384 hostile actions** · covering 93 day(s) through 2026-12-14

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 445 |
| Seen on more than one sensor | 332 |
| Stage-2 hosts named in payloads | 63 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14426 |
| `ssh-bruteforce` | 2401 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 435 |
| `llamacpp-abuse` | 398 |
| `litellm-key-replay` | 351 |
| `docker-abuse` | 321 |
| `ollama-abuse` | 221 |
| `redis-exploit` | 179 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3992 |
| `mcp` | 815 |
| `llamacpp` | 714 |
| `litellm` | 526 |
| `vllm` | 436 |
| `docker` | 418 |
| `ollama` | 341 |
| `jupyter` | 241 |
| `redis` | 189 |
| `hfhub` | 155 |
| `php` | 134 |
| `ray` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2208 |
| `345gs5662d34` | 1109 |
| `admin` | 1059 |
| `ubuntu` | 466 |
| `guest` | 285 |
| `ftpuser` | 281 |
| `user` | 234 |
| `ftp` | 192 |
| `test` | 181 |
| `config` | 176 |
| `george` | 157 |
| `bin` | 156 |
| `1234` | 154 |
| `anton` | 153 |
| `installer` | 153 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1162 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 595 |
| `admin` | 499 |
| `12345678` | 458 |
| `12345` | 412 |
| `1` | 321 |
| `admin123` | 309 |
| `P@ssw0rd` | 296 |
| `1111` | 194 |
| `password` | 184 |
| `admin@123` | 181 |
| `abcd1234` | 177 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1701 |
| `cat` | 1446 |
| `cd` | 1445 |
| `echo` | 1433 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1250 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 858 |
| `chat` | 318 |
| `container_create` | 278 |


_Generated from first-party honeypot capture. CC BY 4.0._
