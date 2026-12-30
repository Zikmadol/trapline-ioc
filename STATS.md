# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8623 attackers** · **2,038,231 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 543 |
| Used a planted canary credential | 674 |
| Seen on more than one sensor | 503 |
| Stage-2 hosts named in payloads | 105 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14965 |
| `ssh-bruteforce` | 2908 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 509 |
| `docker-abuse` | 485 |
| `redis-exploit` | 480 |
| `llamacpp-abuse` | 470 |
| `litellm-key-replay` | 451 |
| `ollama-abuse` | 293 |
| `php-nemesiis` | 171 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4565 |
| `mcp` | 1034 |
| `llamacpp` | 958 |
| `litellm` | 742 |
| `docker` | 673 |
| `vllm` | 614 |
| `ollama` | 550 |
| `redis` | 503 |
| `jupyter` | 390 |
| `php` | 371 |
| `hfhub` | 256 |
| `iis` | 247 |
| `ray` | 166 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2522 |
| `admin` | 1256 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 493 |
| `ftpuser` | 334 |
| `guest` | 324 |
| `user` | 252 |
| `ftp` | 228 |
| `config` | 211 |
| `george` | 193 |
| `test` | 192 |
| `bin` | 192 |
| `1234` | 188 |
| `anton` | 188 |
| `installer` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1380 |
| `345gs5662d34` | 1095 |
| `3245gs5662d34` | 1091 |
| `123` | 826 |
| `1234` | 742 |
| `admin` | 580 |
| `12345678` | 552 |
| `12345` | 472 |
| `1` | 366 |
| `admin123` | 351 |
| `P@ssw0rd` | 345 |
| `1111` | 233 |
| `admin@123` | 217 |
| `abc123` | 211 |
| `abcd1234` | 210 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1767 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1271 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 994 |
| `chat` | 483 |
| `container_create` | 455 |


_Generated from first-party honeypot capture. CC BY 4.0._
