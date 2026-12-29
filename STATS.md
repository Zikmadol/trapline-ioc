# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8543 attackers** · **2,028,801 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 538 |
| Used a planted canary credential | 649 |
| Seen on more than one sensor | 495 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14925 |
| `ssh-bruteforce` | 2868 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 478 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 466 |
| `litellm-key-replay` | 449 |
| `ollama-abuse` | 291 |
| `php-nemesiis` | 169 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4523 |
| `mcp` | 1027 |
| `llamacpp` | 956 |
| `litellm` | 738 |
| `docker` | 663 |
| `vllm` | 608 |
| `ollama` | 545 |
| `redis` | 489 |
| `jupyter` | 384 |
| `php` | 365 |
| `hfhub` | 254 |
| `iis` | 243 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2511 |
| `admin` | 1232 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 490 |
| `ftpuser` | 331 |
| `guest` | 324 |
| `user` | 245 |
| `ftp` | 227 |
| `config` | 211 |
| `bin` | 192 |
| `george` | 192 |
| `test` | 191 |
| `1234` | 188 |
| `anton` | 188 |
| `installer` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1371 |
| `345gs5662d34` | 1097 |
| `3245gs5662d34` | 1091 |
| `123` | 820 |
| `1234` | 732 |
| `admin` | 577 |
| `12345678` | 547 |
| `12345` | 469 |
| `1` | 362 |
| `admin123` | 348 |
| `P@ssw0rd` | 343 |
| `1111` | 232 |
| `admin@123` | 216 |
| `abc123` | 211 |
| `abcd1234` | 210 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1766 |
| `echo` | 1493 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1269 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 992 |
| `chat` | 481 |
| `container_create` | 447 |


_Generated from first-party honeypot capture. CC BY 4.0._
