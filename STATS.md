# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8818 attackers** · **2,063,480 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 552 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 523 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15071 |
| `ssh-bruteforce` | 2969 |
| `ssh-exploit` | 1534 |
| `redis-exploit` | 523 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 493 |
| `llamacpp-abuse` | 479 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 300 |
| `php-nemesiis` | 190 |
| `iis-nemesiis` | 130 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4627 |
| `mcp` | 1049 |
| `llamacpp` | 985 |
| `litellm` | 755 |
| `docker` | 687 |
| `vllm` | 630 |
| `ollama` | 568 |
| `redis` | 546 |
| `php` | 401 |
| `jupyter` | 400 |
| `iis` | 282 |
| `hfhub` | 269 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2558 |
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
| `123456` | 1422 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 851 |
| `1234` | 764 |
| `admin` | 587 |
| `12345678` | 566 |
| `12345` | 486 |
| `1` | 380 |
| `P@ssw0rd` | 358 |
| `admin123` | 357 |
| `1111` | 237 |
| `admin@123` | 219 |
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
| `container_create` | 466 |


_Generated from first-party honeypot capture. CC BY 4.0._
