# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8308 attackers** · **2,007,506 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 516 |
| Used a planted canary credential | 633 |
| Seen on more than one sensor | 473 |
| Stage-2 hosts named in payloads | 101 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14884 |
| `ssh-bruteforce` | 2782 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 505 |
| `llamacpp-abuse` | 458 |
| `docker-abuse` | 452 |
| `litellm-key-replay` | 445 |
| `redis-exploit` | 419 |
| `ollama-abuse` | 286 |
| `php-nemesiis` | 155 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 96 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4430 |
| `mcp` | 1015 |
| `llamacpp` | 936 |
| `litellm` | 724 |
| `docker` | 631 |
| `vllm` | 598 |
| `ollama` | 532 |
| `redis` | 439 |
| `jupyter` | 374 |
| `php` | 330 |
| `hfhub` | 245 |
| `iis` | 224 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2465 |
| `admin` | 1184 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 476 |
| `guest` | 316 |
| `ftpuser` | 316 |
| `user` | 239 |
| `ftp` | 222 |
| `config` | 206 |
| `bin` | 187 |
| `george` | 187 |
| `test` | 185 |
| `1234` | 183 |
| `anton` | 183 |
| `guest1` | 182 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1325 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 789 |
| `1234` | 702 |
| `admin` | 560 |
| `12345678` | 532 |
| `12345` | 451 |
| `1` | 344 |
| `admin123` | 342 |
| `P@ssw0rd` | 338 |
| `1111` | 226 |
| `admin@123` | 211 |
| `abc123` | 206 |
| `abcd1234` | 205 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1756 |
| `cat` | 1485 |
| `echo` | 1484 |
| `cd` | 1451 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 981 |
| `chat` | 468 |
| `container_create` | 416 |


_Generated from first-party honeypot capture. CC BY 4.0._
