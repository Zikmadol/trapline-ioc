# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8845 attackers** · **2,064,437 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 552 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 525 |
| Stage-2 hosts named in payloads | 110 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15077 |
| `ssh-bruteforce` | 2974 |
| `ssh-exploit` | 1534 |
| `redis-exploit` | 528 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 506 |
| `llamacpp-abuse` | 478 |
| `litellm-key-replay` | 454 |
| `ollama-abuse` | 300 |
| `php-nemesiis` | 191 |
| `iis-nemesiis` | 132 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4633 |
| `mcp` | 1051 |
| `llamacpp` | 986 |
| `litellm` | 756 |
| `docker` | 701 |
| `vllm` | 631 |
| `ollama` | 569 |
| `redis` | 551 |
| `php` | 404 |
| `jupyter` | 402 |
| `iis` | 286 |
| `hfhub` | 272 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2563 |
| `admin` | 1287 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 512 |
| `ftpuser` | 342 |
| `guest` | 330 |
| `user` | 257 |
| `ftp` | 231 |
| `config` | 213 |
| `test` | 206 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1423 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 852 |
| `1234` | 766 |
| `admin` | 587 |
| `12345678` | 567 |
| `12345` | 486 |
| `1` | 380 |
| `P@ssw0rd` | 358 |
| `admin123` | 357 |
| `1111` | 237 |
| `admin@123` | 218 |
| `abc123` | 213 |
| `abcd1234` | 212 |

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
| `canary_env` | 998 |
| `chat` | 504 |
| `container_create` | 471 |


_Generated from first-party honeypot capture. CC BY 4.0._
