# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6912 attackers** · **1,892,075 hostile actions** · covering 96 day(s) through 2026-12-17

| signal | count |
|---|---|
| GPU / AI-hardware probing | 418 |
| Used a planted canary credential | 491 |
| Seen on more than one sensor | 361 |
| Stage-2 hosts named in payloads | 69 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14594 |
| `ssh-bruteforce` | 2431 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 469 |
| `llamacpp-abuse` | 407 |
| `litellm-key-replay` | 360 |
| `docker-abuse` | 333 |
| `ollama-abuse` | 236 |
| `redis-exploit` | 231 |
| `jupyter-abuse` | 80 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4035 |
| `mcp` | 871 |
| `llamacpp` | 748 |
| `litellm` | 553 |
| `vllm` | 462 |
| `docker` | 445 |
| `ollama` | 371 |
| `jupyter` | 262 |
| `redis` | 245 |
| `hfhub` | 176 |
| `php` | 157 |
| `ray` | 111 |
| `iis` | 20 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2227 |
| `345gs5662d34` | 1109 |
| `admin` | 1074 |
| `ubuntu` | 468 |
| `guest` | 291 |
| `ftpuser` | 287 |
| `user` | 234 |
| `ftp` | 199 |
| `config` | 183 |
| `test` | 181 |
| `george` | 163 |
| `bin` | 162 |
| `1234` | 160 |
| `anton` | 159 |
| `installer` | 159 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1172 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 602 |
| `admin` | 515 |
| `12345678` | 465 |
| `12345` | 418 |
| `1` | 323 |
| `admin123` | 318 |
| `P@ssw0rd` | 302 |
| `1111` | 200 |
| `password` | 188 |
| `admin@123` | 187 |
| `abc123` | 183 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1707 |
| `cat` | 1448 |
| `cd` | 1445 |
| `echo` | 1439 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1252 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 879 |
| `chat` | 339 |
| `container_create` | 288 |


_Generated from first-party honeypot capture. CC BY 4.0._
