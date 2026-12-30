# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8697 attackers** · **2,047,803 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 547 |
| Used a planted canary credential | 680 |
| Seen on more than one sensor | 510 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15017 |
| `ssh-bruteforce` | 2926 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 514 |
| `redis-exploit` | 500 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 472 |
| `litellm-key-replay` | 452 |
| `ollama-abuse` | 296 |
| `php-nemesiis` | 176 |
| `iis-nemesiis` | 113 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4584 |
| `mcp` | 1045 |
| `llamacpp` | 968 |
| `litellm` | 752 |
| `docker` | 682 |
| `vllm` | 622 |
| `ollama` | 562 |
| `redis` | 523 |
| `jupyter` | 394 |
| `php` | 380 |
| `hfhub` | 261 |
| `iis` | 254 |
| `ray` | 169 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2534 |
| `admin` | 1265 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 497 |
| `ftpuser` | 335 |
| `guest` | 327 |
| `user` | 254 |
| `ftp` | 229 |
| `config` | 212 |
| `test` | 195 |
| `george` | 194 |
| `bin` | 193 |
| `1234` | 189 |
| `anton` | 189 |
| `installer` | 189 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1393 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 835 |
| `1234` | 747 |
| `admin` | 582 |
| `12345678` | 553 |
| `12345` | 477 |
| `1` | 367 |
| `admin123` | 352 |
| `P@ssw0rd` | 348 |
| `1111` | 234 |
| `admin@123` | 218 |
| `abc123` | 212 |
| `abcd1234` | 211 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1770 |
| `echo` | 1494 |
| `cat` | 1492 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1273 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 998 |
| `chat` | 492 |
| `container_create` | 462 |


_Generated from first-party honeypot capture. CC BY 4.0._
