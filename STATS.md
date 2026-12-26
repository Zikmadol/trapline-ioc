# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8046 attackers** · **1,979,366 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 487 |
| Used a planted canary credential | 624 |
| Seen on more than one sensor | 450 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14846 |
| `ssh-bruteforce` | 2713 |
| `ssh-exploit` | 1530 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 448 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 425 |
| `redis-exploit` | 381 |
| `ollama-abuse` | 264 |
| `php-nemesiis` | 126 |
| `jupyter-abuse` | 99 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4350 |
| `mcp` | 985 |
| `llamacpp` | 894 |
| `litellm` | 692 |
| `docker` | 599 |
| `vllm` | 571 |
| `ollama` | 503 |
| `redis` | 401 |
| `jupyter` | 349 |
| `php` | 291 |
| `hfhub` | 231 |
| `iis` | 187 |
| `ray` | 152 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2452 |
| `admin` | 1151 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 471 |
| `guest` | 311 |
| `ftpuser` | 306 |
| `user` | 235 |
| `ftp` | 218 |
| `config` | 202 |
| `george` | 183 |
| `bin` | 181 |
| `test` | 180 |
| `1234` | 179 |
| `anton` | 179 |
| `installer` | 178 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1256 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 752 |
| `1234` | 678 |
| `admin` | 552 |
| `12345678` | 516 |
| `12345` | 437 |
| `admin123` | 338 |
| `1` | 331 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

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
| `canary_env` | 950 |
| `chat` | 440 |
| `container_create` | 384 |


_Generated from first-party honeypot capture. CC BY 4.0._
