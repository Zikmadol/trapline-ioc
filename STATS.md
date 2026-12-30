# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8654 attackers** · **2,041,854 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 544 |
| Used a planted canary credential | 679 |
| Seen on more than one sensor | 506 |
| Stage-2 hosts named in payloads | 105 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14986 |
| `ssh-bruteforce` | 2913 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 510 |
| `redis-exploit` | 490 |
| `docker-abuse` | 487 |
| `llamacpp-abuse` | 471 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 294 |
| `php-nemesiis` | 175 |
| `iis-nemesiis` | 111 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4571 |
| `mcp` | 1039 |
| `llamacpp` | 962 |
| `litellm` | 748 |
| `docker` | 677 |
| `vllm` | 619 |
| `ollama` | 555 |
| `redis` | 513 |
| `jupyter` | 391 |
| `php` | 378 |
| `hfhub` | 259 |
| `iis` | 251 |
| `ray` | 168 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2526 |
| `admin` | 1257 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 495 |
| `ftpuser` | 334 |
| `guest` | 325 |
| `user` | 254 |
| `ftp` | 229 |
| `config` | 212 |
| `test` | 194 |
| `george` | 193 |
| `bin` | 192 |
| `1234` | 189 |
| `installer` | 189 |
| `anton` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1384 |
| `345gs5662d34` | 1095 |
| `3245gs5662d34` | 1091 |
| `123` | 827 |
| `1234` | 744 |
| `admin` | 582 |
| `12345678` | 552 |
| `12345` | 473 |
| `1` | 366 |
| `admin123` | 352 |
| `P@ssw0rd` | 345 |
| `1111` | 233 |
| `admin@123` | 218 |
| `abc123` | 211 |
| `abcd1234` | 211 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1767 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1272 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 995 |
| `chat` | 485 |
| `container_create` | 457 |


_Generated from first-party honeypot capture. CC BY 4.0._
