# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6999 attackers** · **1,895,289 hostile actions** · covering 97 day(s) through 2026-12-18

| signal | count |
|---|---|
| GPU / AI-hardware probing | 423 |
| Used a planted canary credential | 511 |
| Seen on more than one sensor | 369 |
| Stage-2 hosts named in payloads | 71 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14637 |
| `ssh-bruteforce` | 2439 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 473 |
| `llamacpp-abuse` | 414 |
| `litellm-key-replay` | 363 |
| `docker-abuse` | 336 |
| `redis-exploit` | 246 |
| `ollama-abuse` | 237 |
| `jupyter-abuse` | 82 |
| `litellm-abuse` | 56 |
| `php-nemesiis` | 53 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4047 |
| `mcp` | 883 |
| `llamacpp` | 769 |
| `litellm` | 565 |
| `vllm` | 475 |
| `docker` | 453 |
| `ollama` | 382 |
| `jupyter` | 270 |
| `redis` | 260 |
| `hfhub` | 182 |
| `php` | 169 |
| `ray` | 117 |
| `iis` | 34 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2231 |
| `345gs5662d34` | 1109 |
| `admin` | 1078 |
| `ubuntu` | 468 |
| `guest` | 293 |
| `ftpuser` | 289 |
| `user` | 234 |
| `ftp` | 201 |
| `config` | 185 |
| `test` | 181 |
| `george` | 165 |
| `bin` | 164 |
| `1234` | 162 |
| `anton` | 161 |
| `installer` | 161 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1174 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 604 |
| `admin` | 521 |
| `12345678` | 467 |
| `12345` | 420 |
| `1` | 323 |
| `admin123` | 320 |
| `P@ssw0rd` | 304 |
| `1111` | 202 |
| `admin@123` | 189 |
| `password` | 188 |
| `abc123` | 185 |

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
| `canary_env` | 881 |
| `chat` | 350 |
| `container_create` | 291 |


_Generated from first-party honeypot capture. CC BY 4.0._
