# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7462 attackers** · **6,354,024 hostile actions** · covering 86 day(s) through 2026-12-07

| signal | count |
|---|---|
| GPU / AI-hardware probing | 388 |
| Used a planted canary credential | 361 |
| Seen on more than one sensor | 607 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13978 |
| `ssh-bruteforce` | 2196 |
| `ssh-exploit` | 1518 |
| `redis-exploit` | 1484 |
| `mcp-abuse` | 410 |
| `llamacpp-abuse` | 361 |
| `litellm-key-replay` | 329 |
| `docker-abuse` | 270 |
| `ollama-abuse` | 200 |
| `jupyter-abuse` | 68 |
| `litellm-abuse` | 48 |
| `vllm-abuse` | 47 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3912 |
| `redis` | 1523 |
| `mcp` | 933 |
| `llamacpp` | 863 |
| `litellm` | 614 |
| `vllm` | 594 |
| `docker` | 456 |
| `jupyter` | 426 |
| `ollama` | 367 |
| `hfhub` | 328 |
| `php` | 248 |
| `ray` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2156 |
| `345gs5662d34` | 1109 |
| `admin` | 1022 |
| `ubuntu` | 446 |
| `guest` | 265 |
| `ftpuser` | 265 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 174 |
| `config` | 159 |
| `george` | 141 |
| `bin` | 140 |
| `1234` | 138 |
| `anton` | 137 |
| `installer` | 137 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1124 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 678 |
| `1234` | 576 |
| `admin` | 467 |
| `12345678` | 443 |
| `12345` | 393 |
| `1` | 317 |
| `admin123` | 289 |
| `P@ssw0rd` | 280 |
| `password` | 183 |
| `1111` | 178 |
| `123456789` | 165 |
| `admin@123` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1681 |
| `cd` | 1440 |
| `cat` | 1433 |
| `echo` | 1419 |
| `crontab` | 1361 |
| `lscpu` | 1353 |
| `ls` | 1239 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1088 |
| `PING` | 895 |
| `canary_env` | 794 |


_Generated from first-party honeypot capture. CC BY 4.0._
