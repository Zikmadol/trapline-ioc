# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8040 attackers** · **1,978,764 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 486 |
| Used a planted canary credential | 623 |
| Seen on more than one sensor | 449 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14845 |
| `ssh-bruteforce` | 2709 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 448 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 424 |
| `redis-exploit` | 381 |
| `ollama-abuse` | 264 |
| `php-nemesiis` | 125 |
| `jupyter-abuse` | 98 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4348 |
| `mcp` | 984 |
| `llamacpp` | 892 |
| `litellm` | 691 |
| `docker` | 598 |
| `vllm` | 569 |
| `ollama` | 502 |
| `redis` | 401 |
| `jupyter` | 347 |
| `php` | 290 |
| `hfhub` | 231 |
| `iis` | 186 |
| `ray` | 152 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2454 |
| `admin` | 1150 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 471 |
| `guest` | 310 |
| `ftpuser` | 305 |
| `user` | 235 |
| `ftp` | 217 |
| `config` | 201 |
| `george` | 181 |
| `test` | 180 |
| `bin` | 180 |
| `1234` | 178 |
| `anton` | 178 |
| `installer` | 177 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1254 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 750 |
| `1234` | 677 |
| `admin` | 551 |
| `12345678` | 515 |
| `12345` | 436 |
| `admin123` | 337 |
| `1` | 331 |
| `P@ssw0rd` | 319 |
| `1111` | 221 |
| `admin@123` | 205 |
| `abc123` | 201 |
| `abcd1234` | 200 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1738 |
| `cat` | 1471 |
| `echo` | 1467 |
| `cd` | 1447 |
| `crontab` | 1372 |
| `lscpu` | 1365 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 949 |
| `chat` | 440 |
| `container_create` | 383 |


_Generated from first-party honeypot capture. CC BY 4.0._
