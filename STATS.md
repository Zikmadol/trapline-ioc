# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8479 attackers** · **2,019,151 hostile actions** · covering 108 day(s) through 2026-12-29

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
| `ssh-bruteforce` | 2851 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 507 |
| `docker-abuse` | 470 |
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
| `ssh` | 4501 |
| `mcp` | 1024 |
| `llamacpp` | 953 |
| `litellm` | 732 |
| `docker` | 654 |
| `vllm` | 604 |
| `ollama` | 543 |
| `redis` | 477 |
| `jupyter` | 381 |
| `php` | 354 |
| `hfhub` | 252 |
| `iis` | 235 |
| `ray` | 164 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2498 |
| `admin` | 1223 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 328 |
| `guest` | 320 |
| `user` | 241 |
| `ftp` | 225 |
| `config` | 209 |
| `bin` | 190 |
| `george` | 190 |
| `test` | 189 |
| `1234` | 186 |
| `anton` | 186 |
| `installer` | 186 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1358 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 810 |
| `1234` | 725 |
| `admin` | 570 |
| `12345678` | 542 |
| `12345` | 464 |
| `1` | 363 |
| `admin123` | 346 |
| `P@ssw0rd` | 340 |
| `1111` | 230 |
| `admin@123` | 214 |
| `abc123` | 209 |
| `abcd1234` | 208 |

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
| `container_create` | 439 |


_Generated from first-party honeypot capture. CC BY 4.0._
