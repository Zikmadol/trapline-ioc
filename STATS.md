# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8570 attackers** · **2,033,344 hostile actions** · covering 109 day(s) through 2026-12-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 539 |
| Used a planted canary credential | 655 |
| Seen on more than one sensor | 497 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14936 |
| `ssh-bruteforce` | 2884 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 508 |
| `docker-abuse` | 478 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 469 |
| `litellm-key-replay` | 450 |
| `ollama-abuse` | 292 |
| `php-nemesiis` | 170 |
| `iis-nemesiis` | 109 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4540 |
| `mcp` | 1027 |
| `llamacpp` | 956 |
| `litellm` | 739 |
| `docker` | 663 |
| `vllm` | 610 |
| `ollama` | 547 |
| `redis` | 492 |
| `jupyter` | 386 |
| `php` | 367 |
| `hfhub` | 255 |
| `iis` | 244 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2516 |
| `admin` | 1238 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 491 |
| `ftpuser` | 332 |
| `guest` | 324 |
| `user` | 248 |
| `ftp` | 227 |
| `config` | 211 |
| `test` | 192 |
| `bin` | 192 |
| `george` | 192 |
| `1234` | 188 |
| `anton` | 188 |
| `installer` | 188 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1373 |
| `345gs5662d34` | 1096 |
| `3245gs5662d34` | 1091 |
| `123` | 821 |
| `1234` | 737 |
| `admin` | 577 |
| `12345678` | 548 |
| `12345` | 469 |
| `1` | 363 |
| `admin123` | 349 |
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
| `ls` | 1270 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 993 |
| `chat` | 481 |
| `container_create` | 448 |


_Generated from first-party honeypot capture. CC BY 4.0._
