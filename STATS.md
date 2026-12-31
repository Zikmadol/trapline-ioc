# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8871 attackers** · **2,065,600 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 553 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 527 |
| Stage-2 hosts named in payloads | 110 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15088 |
| `ssh-bruteforce` | 2985 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 531 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 505 |
| `llamacpp-abuse` | 479 |
| `litellm-key-replay` | 454 |
| `ollama-abuse` | 300 |
| `php-nemesiis` | 194 |
| `iis-nemesiis` | 136 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4643 |
| `mcp` | 1051 |
| `llamacpp` | 988 |
| `litellm` | 757 |
| `docker` | 702 |
| `vllm` | 632 |
| `ollama` | 569 |
| `redis` | 554 |
| `php` | 408 |
| `jupyter` | 402 |
| `iis` | 290 |
| `hfhub` | 272 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2571 |
| `admin` | 1290 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 513 |
| `ftpuser` | 345 |
| `guest` | 331 |
| `user` | 256 |
| `ftp` | 232 |
| `config` | 214 |
| `test` | 207 |
| `bin` | 196 |
| `george` | 196 |
| `1234` | 191 |
| `anton` | 191 |
| `installer` | 191 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1427 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 852 |
| `1234` | 767 |
| `admin` | 588 |
| `12345678` | 569 |
| `12345` | 490 |
| `1` | 382 |
| `P@ssw0rd` | 361 |
| `admin123` | 358 |
| `1111` | 238 |
| `admin@123` | 219 |
| `abc123` | 214 |
| `abcd1234` | 213 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1774 |
| `echo` | 1498 |
| `cat` | 1495 |
| `cd` | 1455 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1277 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1000 |
| `chat` | 504 |
| `container_create` | 472 |


_Generated from first-party honeypot capture. CC BY 4.0._
