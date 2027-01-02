# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**9092 attackers** · **2,082,932 hostile actions** · covering 112 day(s) through 2027-01-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 565 |
| Used a planted canary credential | 701 |
| Seen on more than one sensor | 543 |
| Stage-2 hosts named in payloads | 115 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15147 |
| `ssh-bruteforce` | 3070 |
| `ssh-exploit` | 1531 |
| `redis-exploit` | 580 |
| `mcp-abuse` | 516 |
| `docker-abuse` | 512 |
| `llamacpp-abuse` | 484 |
| `litellm-key-replay` | 461 |
| `ollama-abuse` | 309 |
| `php-nemesiis` | 206 |
| `iis-nemesiis` | 164 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4733 |
| `mcp` | 1062 |
| `llamacpp` | 1006 |
| `litellm` | 776 |
| `docker` | 717 |
| `vllm` | 644 |
| `redis` | 603 |
| `ollama` | 584 |
| `php` | 428 |
| `jupyter` | 412 |
| `iis` | 333 |
| `hfhub` | 285 |
| `ray` | 177 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2591 |
| `admin` | 1314 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 596 |
| `ftpuser` | 355 |
| `guest` | 333 |
| `user` | 258 |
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
| `123456` | 1459 |
| `345gs5662d34` | 1091 |
| `3245gs5662d34` | 1089 |
| `123` | 867 |
| `1234` | 782 |
| `admin` | 594 |
| `12345678` | 581 |
| `12345` | 504 |
| `1` | 397 |
| `P@ssw0rd` | 368 |
| `admin123` | 362 |
| `1111` | 243 |
| `admin@123` | 222 |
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
| `chat` | 518 |
| `container_create` | 483 |


_Generated from first-party honeypot capture. CC BY 4.0._
