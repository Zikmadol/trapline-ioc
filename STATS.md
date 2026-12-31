# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8734 attackers** · **2,050,105 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 550 |
| Used a planted canary credential | 689 |
| Seen on more than one sensor | 518 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15048 |
| `ssh-bruteforce` | 2939 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 514 |
| `redis-exploit` | 505 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 472 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 297 |
| `php-nemesiis` | 181 |
| `iis-nemesiis` | 117 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4596 |
| `mcp` | 1047 |
| `llamacpp` | 970 |
| `litellm` | 753 |
| `docker` | 683 |
| `vllm` | 624 |
| `ollama` | 563 |
| `redis` | 528 |
| `jupyter` | 396 |
| `php` | 389 |
| `hfhub` | 262 |
| `iis` | 262 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2538 |
| `admin` | 1275 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 502 |
| `ftpuser` | 338 |
| `guest` | 329 |
| `user` | 256 |
| `ftp` | 230 |
| `config` | 213 |
| `test` | 198 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1403 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 840 |
| `1234` | 755 |
| `admin` | 584 |
| `12345678` | 558 |
| `12345` | 481 |
| `1` | 374 |
| `admin123` | 354 |
| `P@ssw0rd` | 352 |
| `1111` | 236 |
| `admin@123` | 219 |
| `abc123` | 213 |
| `abcd1234` | 212 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1771 |
| `echo` | 1495 |
| `cat` | 1493 |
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
| `chat` | 493 |
| `container_create` | 463 |


_Generated from first-party honeypot capture. CC BY 4.0._
