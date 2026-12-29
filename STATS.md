# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8498 attackers** · **2,025,163 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 534 |
| Used a planted canary credential | 646 |
| Seen on more than one sensor | 491 |
| Stage-2 hosts named in payloads | 104 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14915 |
| `ssh-bruteforce` | 2855 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 507 |
| `docker-abuse` | 473 |
| `llamacpp-abuse` | 469 |
| `redis-exploit` | 460 |
| `litellm-key-replay` | 447 |
| `ollama-abuse` | 289 |
| `php-nemesiis` | 167 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 104 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4507 |
| `mcp` | 1024 |
| `llamacpp` | 956 |
| `litellm` | 733 |
| `docker` | 658 |
| `vllm` | 605 |
| `ollama` | 543 |
| `redis` | 483 |
| `jupyter` | 383 |
| `php` | 360 |
| `hfhub` | 253 |
| `iis` | 237 |
| `ray` | 165 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2502 |
| `admin` | 1227 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 488 |
| `ftpuser` | 329 |
| `guest` | 321 |
| `user` | 242 |
| `ftp` | 226 |
| `config` | 210 |
| `bin` | 191 |
| `george` | 191 |
| `test` | 190 |
| `1234` | 187 |
| `anton` | 187 |
| `installer` | 187 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1363 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 815 |
| `1234` | 729 |
| `admin` | 573 |
| `12345678` | 544 |
| `12345` | 466 |
| `1` | 363 |
| `admin123` | 347 |
| `P@ssw0rd` | 341 |
| `1111` | 231 |
| `admin@123` | 215 |
| `abc123` | 210 |
| `abcd1234` | 209 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1764 |
| `echo` | 1491 |
| `cat` | 1490 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1268 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 989 |
| `chat` | 480 |
| `container_create` | 442 |


_Generated from first-party honeypot capture. CC BY 4.0._
