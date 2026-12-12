# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7696 attackers** · **6,584,178 hostile actions** · covering 91 day(s) through 2026-12-12

| signal | count |
|---|---|
| GPU / AI-hardware probing | 408 |
| Used a planted canary credential | 433 |
| Seen on more than one sensor | 511 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14385 |
| `ssh-bruteforce` | 2368 |
| `ssh-exploit` | 1532 |
| `redis-exploit` | 1350 |
| `mcp-abuse` | 427 |
| `llamacpp-abuse` | 385 |
| `litellm-key-replay` | 339 |
| `docker-abuse` | 299 |
| `ollama-abuse` | 212 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4050 |
| `redis` | 1395 |
| `mcp` | 942 |
| `llamacpp` | 864 |
| `litellm` | 631 |
| `vllm` | 573 |
| `docker` | 458 |
| `jupyter` | 401 |
| `ollama` | 369 |
| `hfhub` | 288 |
| `php` | 186 |
| `ray` | 116 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2194 |
| `345gs5662d34` | 1109 |
| `admin` | 1050 |
| `ubuntu` | 462 |
| `guest` | 278 |
| `ftpuser` | 274 |
| `user` | 233 |
| `ftp` | 185 |
| `test` | 180 |
| `config` | 169 |
| `george` | 151 |
| `bin` | 150 |
| `1234` | 148 |
| `anton` | 147 |
| `installer` | 147 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1151 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 698 |
| `1234` | 587 |
| `admin` | 490 |
| `12345678` | 453 |
| `12345` | 406 |
| `1` | 317 |
| `admin123` | 302 |
| `P@ssw0rd` | 291 |
| `1111` | 188 |
| `password` | 185 |
| `admin@123` | 174 |
| `abcd1234` | 170 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1696 |
| `cd` | 1444 |
| `cat` | 1441 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1245 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 947 |
| `canary_env` | 842 |
| `PING` | 810 |


_Generated from first-party honeypot capture. CC BY 4.0._
