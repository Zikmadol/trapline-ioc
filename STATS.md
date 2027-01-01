# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8948 attackers** · **2,072,779 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 556 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 532 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15113 |
| `ssh-bruteforce` | 3006 |
| `ssh-exploit` | 1532 |
| `redis-exploit` | 548 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 507 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 456 |
| `ollama-abuse` | 304 |
| `php-nemesiis` | 199 |
| `iis-nemesiis` | 158 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4664 |
| `mcp` | 1054 |
| `llamacpp` | 994 |
| `litellm` | 762 |
| `docker` | 705 |
| `vllm` | 635 |
| `ollama` | 576 |
| `redis` | 571 |
| `php` | 415 |
| `jupyter` | 405 |
| `iis` | 317 |
| `hfhub` | 277 |
| `ray` | 173 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2585 |
| `admin` | 1307 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 523 |
| `ftpuser` | 351 |
| `guest` | 331 |
| `user` | 259 |
| `ftp` | 234 |
| `config` | 215 |
| `test` | 213 |
| `bin` | 198 |
| `george` | 197 |
| `1234` | 192 |
| `anton` | 192 |
| `installer` | 192 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1450 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 863 |
| `1234` | 776 |
| `admin` | 591 |
| `12345678` | 579 |
| `12345` | 499 |
| `1` | 394 |
| `P@ssw0rd` | 365 |
| `admin123` | 360 |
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
| `ls` | 1278 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1002 |
| `chat` | 510 |
| `container_create` | 475 |


_Generated from first-party honeypot capture. CC BY 4.0._
