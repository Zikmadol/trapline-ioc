# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8924 attackers** · **2,069,635 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 555 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 530 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15105 |
| `ssh-bruteforce` | 3001 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 542 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 507 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 456 |
| `ollama-abuse` | 305 |
| `php-nemesiis` | 198 |
| `iis-nemesiis` | 147 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4659 |
| `mcp` | 1054 |
| `llamacpp` | 992 |
| `litellm` | 760 |
| `docker` | 705 |
| `vllm` | 634 |
| `ollama` | 575 |
| `redis` | 565 |
| `php` | 414 |
| `jupyter` | 405 |
| `iis` | 306 |
| `hfhub` | 276 |
| `ray` | 173 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2584 |
| `admin` | 1305 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 522 |
| `ftpuser` | 349 |
| `guest` | 331 |
| `user` | 259 |
| `ftp` | 233 |
| `config` | 215 |
| `test` | 212 |
| `bin` | 196 |
| `george` | 196 |
| `1234` | 192 |
| `installer` | 192 |
| `anton` | 191 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1442 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 860 |
| `1234` | 775 |
| `admin` | 591 |
| `12345678` | 576 |
| `12345` | 498 |
| `1` | 392 |
| `P@ssw0rd` | 362 |
| `admin123` | 359 |
| `1111` | 239 |
| `admin@123` | 220 |
| `abc123` | 215 |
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
| `canary_env` | 1001 |
| `chat` | 509 |
| `container_create` | 474 |


_Generated from first-party honeypot capture. CC BY 4.0._
