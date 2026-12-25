# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7977 attackers** · **1,969,812 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 477 |
| Used a planted canary credential | 619 |
| Seen on more than one sensor | 443 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14834 |
| `ssh-bruteforce` | 2686 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 447 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 410 |
| `redis-exploit` | 372 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 121 |
| `jupyter-abuse` | 94 |
| `iis-nemesiis` | 84 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4322 |
| `mcp` | 974 |
| `llamacpp` | 880 |
| `litellm` | 686 |
| `docker` | 585 |
| `vllm` | 561 |
| `ollama` | 497 |
| `redis` | 392 |
| `jupyter` | 340 |
| `php` | 283 |
| `hfhub` | 226 |
| `iis` | 174 |
| `ray` | 150 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2456 |
| `admin` | 1147 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 309 |
| `ftpuser` | 304 |
| `user` | 237 |
| `ftp` | 216 |
| `config` | 200 |
| `test` | 180 |
| `george` | 180 |
| `bin` | 179 |
| `1234` | 177 |
| `anton` | 176 |
| `installer` | 176 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1229 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 729 |
| `1234` | 676 |
| `admin` | 550 |
| `12345678` | 514 |
| `12345` | 435 |
| `admin123` | 335 |
| `1` | 331 |
| `P@ssw0rd` | 318 |
| `1111` | 220 |
| `admin@123` | 204 |
| `abc123` | 200 |
| `abcd1234` | 199 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1733 |
| `cat` | 1467 |
| `echo` | 1462 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 942 |
| `chat` | 439 |
| `container_create` | 369 |


_Generated from first-party honeypot capture. CC BY 4.0._
