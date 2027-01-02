# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**9114 attackers** · **2,084,368 hostile actions** · covering 112 day(s) through 2027-01-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 565 |
| Used a planted canary credential | 701 |
| Seen on more than one sensor | 547 |
| Stage-2 hosts named in payloads | 115 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15150 |
| `ssh-bruteforce` | 3077 |
| `ssh-exploit` | 1531 |
| `redis-exploit` | 586 |
| `mcp-abuse` | 516 |
| `docker-abuse` | 511 |
| `llamacpp-abuse` | 488 |
| `litellm-key-replay` | 461 |
| `ollama-abuse` | 310 |
| `php-nemesiis` | 209 |
| `iis-nemesiis` | 166 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4742 |
| `mcp` | 1064 |
| `llamacpp` | 1012 |
| `litellm` | 778 |
| `docker` | 717 |
| `vllm` | 646 |
| `redis` | 609 |
| `ollama` | 586 |
| `php` | 432 |
| `jupyter` | 415 |
| `iis` | 334 |
| `hfhub` | 288 |
| `ray` | 177 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2596 |
| `admin` | 1315 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 597 |
| `ftpuser` | 356 |
| `guest` | 333 |
| `user` | 259 |
| `ftp` | 236 |
| `config` | 217 |
| `test` | 216 |
| `bin` | 201 |
| `george` | 199 |
| `1234` | 194 |
| `anton` | 194 |
| `installer` | 194 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1461 |
| `345gs5662d34` | 1091 |
| `3245gs5662d34` | 1089 |
| `123` | 869 |
| `1234` | 784 |
| `admin` | 594 |
| `12345678` | 585 |
| `12345` | 508 |
| `1` | 398 |
| `P@ssw0rd` | 369 |
| `admin123` | 361 |
| `1111` | 243 |
| `admin@123` | 223 |
| `abc123` | 217 |
| `abcd1234` | 216 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1783 |
| `echo` | 1507 |
| `cat` | 1502 |
| `cd` | 1456 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1280 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1009 |
| `chat` | 523 |
| `container_create` | 483 |


_Generated from first-party honeypot capture. CC BY 4.0._
