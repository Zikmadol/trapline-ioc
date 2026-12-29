# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8431 attackers** · **2,015,452 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 527 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 480 |
| Stage-2 hosts named in payloads | 102 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14892 |
| `ssh-bruteforce` | 2843 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 507 |
| `llamacpp-abuse` | 465 |
| `docker-abuse` | 462 |
| `litellm-key-replay` | 446 |
| `redis-exploit` | 441 |
| `ollama-abuse` | 287 |
| `php-nemesiis` | 162 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 101 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4492 |
| `mcp` | 1021 |
| `llamacpp` | 950 |
| `litellm` | 729 |
| `docker` | 644 |
| `vllm` | 601 |
| `ollama` | 538 |
| `redis` | 463 |
| `jupyter` | 380 |
| `php` | 344 |
| `hfhub` | 251 |
| `iis` | 233 |
| `ray` | 163 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2493 |
| `admin` | 1217 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 327 |
| `guest` | 319 |
| `user` | 241 |
| `ftp` | 224 |
| `config` | 208 |
| `test` | 189 |
| `bin` | 189 |
| `george` | 189 |
| `1234` | 185 |
| `anton` | 185 |
| `installer` | 185 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1352 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 806 |
| `1234` | 720 |
| `admin` | 569 |
| `12345678` | 539 |
| `12345` | 460 |
| `1` | 359 |
| `admin123` | 345 |
| `P@ssw0rd` | 339 |
| `1111` | 230 |
| `admin@123` | 213 |
| `abc123` | 208 |
| `abcd1234` | 207 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1761 |
| `cat` | 1490 |
| `echo` | 1489 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1266 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 987 |
| `chat` | 474 |
| `container_create` | 429 |


_Generated from first-party honeypot capture. CC BY 4.0._
