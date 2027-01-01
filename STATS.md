# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8919 attackers** · **2,069,405 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 555 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 530 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15103 |
| `ssh-bruteforce` | 2999 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 542 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 507 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 456 |
| `ollama-abuse` | 305 |
| `php-nemesiis` | 197 |
| `iis-nemesiis` | 145 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4657 |
| `mcp` | 1054 |
| `llamacpp` | 992 |
| `litellm` | 760 |
| `docker` | 705 |
| `vllm` | 634 |
| `ollama` | 575 |
| `redis` | 565 |
| `php` | 413 |
| `jupyter` | 405 |
| `iis` | 304 |
| `hfhub` | 276 |
| `ray` | 173 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2582 |
| `admin` | 1304 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 521 |
| `ftpuser` | 349 |
| `guest` | 330 |
| `user` | 258 |
| `ftp` | 232 |
| `config` | 214 |
| `test` | 211 |
| `bin` | 196 |
| `george` | 196 |
| `1234` | 191 |
| `anton` | 191 |
| `installer` | 191 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1440 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 860 |
| `1234` | 774 |
| `admin` | 591 |
| `12345678` | 575 |
| `12345` | 497 |
| `1` | 391 |
| `P@ssw0rd` | 362 |
| `admin123` | 358 |
| `1111` | 239 |
| `admin@123` | 219 |
| `abc123` | 215 |
| `abcd1234` | 213 |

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
