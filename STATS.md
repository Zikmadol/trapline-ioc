# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**9118 attackers** · **2,084,537 hostile actions** · covering 112 day(s) through 2027-01-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 565 |
| Used a planted canary credential | 701 |
| Seen on more than one sensor | 548 |
| Stage-2 hosts named in payloads | 115 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15150 |
| `ssh-bruteforce` | 3078 |
| `ssh-exploit` | 1531 |
| `redis-exploit` | 588 |
| `mcp-abuse` | 516 |
| `docker-abuse` | 511 |
| `llamacpp-abuse` | 488 |
| `litellm-key-replay` | 462 |
| `ollama-abuse` | 310 |
| `php-nemesiis` | 209 |
| `iis-nemesiis` | 166 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4743 |
| `mcp` | 1065 |
| `llamacpp` | 1013 |
| `litellm` | 779 |
| `docker` | 718 |
| `vllm` | 647 |
| `redis` | 611 |
| `ollama` | 587 |
| `php` | 433 |
| `jupyter` | 416 |
| `iis` | 335 |
| `hfhub` | 289 |
| `ray` | 178 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2598 |
| `admin` | 1316 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 598 |
| `ftpuser` | 357 |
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
| `123` | 870 |
| `1234` | 784 |
| `admin` | 594 |
| `12345678` | 585 |
| `12345` | 508 |
| `1` | 399 |
| `P@ssw0rd` | 370 |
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
