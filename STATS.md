# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8933 attackers** · **2,070,060 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 555 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 532 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15106 |
| `ssh-bruteforce` | 3002 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 544 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 507 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 456 |
| `ollama-abuse` | 305 |
| `php-nemesiis` | 199 |
| `iis-nemesiis` | 151 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4661 |
| `mcp` | 1054 |
| `llamacpp` | 993 |
| `litellm` | 762 |
| `docker` | 705 |
| `vllm` | 634 |
| `ollama` | 576 |
| `redis` | 567 |
| `php` | 415 |
| `jupyter` | 405 |
| `iis` | 310 |
| `hfhub` | 276 |
| `ray` | 173 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2584 |
| `admin` | 1305 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 522 |
| `ftpuser` | 351 |
| `guest` | 331 |
| `user` | 258 |
| `ftp` | 233 |
| `config` | 215 |
| `test` | 211 |
| `bin` | 197 |
| `george` | 197 |
| `1234` | 192 |
| `anton` | 192 |
| `installer` | 192 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1444 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 860 |
| `1234` | 775 |
| `admin` | 591 |
| `12345678` | 577 |
| `12345` | 498 |
| `1` | 392 |
| `P@ssw0rd` | 364 |
| `admin123` | 359 |
| `1111` | 240 |
| `admin@123` | 220 |
| `abc123` | 216 |
| `abcd1234` | 214 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1774 |
| `echo` | 1498 |
| `cat` | 1495 |
| `cd` | 1455 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1277 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1002 |
| `chat` | 509 |
| `container_create` | 474 |


_Generated from first-party honeypot capture. CC BY 4.0._
