# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8711 attackers** · **2,048,993 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 548 |
| Used a planted canary credential | 687 |
| Seen on more than one sensor | 513 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15037 |
| `ssh-bruteforce` | 2931 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 514 |
| `redis-exploit` | 501 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 472 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 296 |
| `php-nemesiis` | 177 |
| `iis-nemesiis` | 114 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4587 |
| `mcp` | 1045 |
| `llamacpp` | 968 |
| `litellm` | 753 |
| `docker` | 682 |
| `vllm` | 622 |
| `ollama` | 562 |
| `redis` | 524 |
| `jupyter` | 394 |
| `php` | 384 |
| `hfhub` | 261 |
| `iis` | 255 |
| `ray` | 169 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2534 |
| `admin` | 1268 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 498 |
| `ftpuser` | 336 |
| `guest` | 327 |
| `user` | 255 |
| `ftp` | 229 |
| `config` | 212 |
| `test` | 196 |
| `george` | 194 |
| `bin` | 193 |
| `1234` | 189 |
| `anton` | 189 |
| `installer` | 189 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1398 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 839 |
| `1234` | 753 |
| `admin` | 582 |
| `12345678` | 557 |
| `12345` | 478 |
| `1` | 370 |
| `admin123` | 353 |
| `P@ssw0rd` | 349 |
| `1111` | 235 |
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
