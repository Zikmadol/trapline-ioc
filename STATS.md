# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8481 attackers** · **2,021,019 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 531 |
| Used a planted canary credential | 646 |
| Seen on more than one sensor | 486 |
| Stage-2 hosts named in payloads | 103 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14910 |
| `ssh-bruteforce` | 2852 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 507 |
| `docker-abuse` | 471 |
| `llamacpp-abuse` | 467 |
| `redis-exploit` | 454 |
| `litellm-key-replay` | 447 |
| `ollama-abuse` | 289 |
| `php-nemesiis` | 166 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 103 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4502 |
| `mcp` | 1024 |
| `llamacpp` | 953 |
| `litellm` | 732 |
| `docker` | 655 |
| `vllm` | 604 |
| `ollama` | 543 |
| `redis` | 477 |
| `jupyter` | 381 |
| `php` | 355 |
| `hfhub` | 252 |
| `iis` | 235 |
| `ray` | 164 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2499 |
| `admin` | 1225 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 329 |
| `guest` | 321 |
| `user` | 241 |
| `ftp` | 226 |
| `config` | 210 |
| `bin` | 191 |
| `george` | 191 |
| `test` | 189 |
| `1234` | 187 |
| `anton` | 187 |
| `installer` | 187 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1361 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 811 |
| `1234` | 727 |
| `admin` | 571 |
| `12345678` | 543 |
| `12345` | 466 |
| `1` | 362 |
| `admin123` | 347 |
| `P@ssw0rd` | 341 |
| `1111` | 231 |
| `admin@123` | 215 |
| `abc123` | 210 |
| `abcd1234` | 209 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1762 |
| `echo` | 1490 |
| `cat` | 1490 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1267 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 988 |
| `chat` | 480 |
| `container_create` | 440 |


_Generated from first-party honeypot capture. CC BY 4.0._
