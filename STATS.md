# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8328 attackers** · **2,009,074 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 517 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 474 |
| Stage-2 hosts named in payloads | 101 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14888 |
| `ssh-bruteforce` | 2788 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 505 |
| `llamacpp-abuse` | 459 |
| `docker-abuse` | 453 |
| `litellm-key-replay` | 445 |
| `redis-exploit` | 424 |
| `ollama-abuse` | 286 |
| `php-nemesiis` | 157 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 96 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4437 |
| `mcp` | 1018 |
| `llamacpp` | 938 |
| `litellm` | 725 |
| `docker` | 633 |
| `vllm` | 598 |
| `ollama` | 533 |
| `redis` | 445 |
| `jupyter` | 376 |
| `php` | 332 |
| `hfhub` | 246 |
| `iis` | 225 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2470 |
| `admin` | 1189 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 477 |
| `guest` | 318 |
| `ftpuser` | 318 |
| `user` | 240 |
| `ftp` | 223 |
| `config` | 207 |
| `bin` | 188 |
| `george` | 188 |
| `test` | 186 |
| `1234` | 184 |
| `anton` | 184 |
| `guest1` | 183 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1331 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 792 |
| `1234` | 706 |
| `admin` | 562 |
| `12345678` | 534 |
| `12345` | 454 |
| `1` | 348 |
| `admin123` | 343 |
| `P@ssw0rd` | 339 |
| `1111` | 227 |
| `admin@123` | 212 |
| `abc123` | 207 |
| `abcd1234` | 206 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1757 |
| `cat` | 1486 |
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
| `canary_env` | 982 |
| `chat` | 468 |
| `container_create` | 418 |


_Generated from first-party honeypot capture. CC BY 4.0._
