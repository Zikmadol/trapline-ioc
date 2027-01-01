# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8967 attackers** · **2,074,964 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 557 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 537 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15120 |
| `ssh-bruteforce` | 3010 |
| `ssh-exploit` | 1530 |
| `redis-exploit` | 556 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 507 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 457 |
| `ollama-abuse` | 305 |
| `php-nemesiis` | 200 |
| `iis-nemesiis` | 163 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4667 |
| `mcp` | 1056 |
| `llamacpp` | 997 |
| `litellm` | 764 |
| `docker` | 710 |
| `vllm` | 636 |
| `redis` | 579 |
| `ollama` | 578 |
| `php` | 418 |
| `jupyter` | 408 |
| `iis` | 327 |
| `hfhub` | 280 |
| `ray` | 174 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2585 |
| `admin` | 1309 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 522 |
| `ftpuser` | 352 |
| `guest` | 331 |
| `user` | 258 |
| `ftp` | 234 |
| `test` | 215 |
| `config` | 215 |
| `bin` | 198 |
| `george` | 197 |
| `1234` | 192 |
| `anton` | 192 |
| `installer` | 192 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1455 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 866 |
| `1234` | 778 |
| `admin` | 591 |
| `12345678` | 579 |
| `12345` | 501 |
| `1` | 396 |
| `P@ssw0rd` | 366 |
| `admin123` | 360 |
| `1111` | 241 |
| `admin@123` | 220 |
| `abc123` | 215 |
| `abcd1234` | 214 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1776 |
| `echo` | 1499 |
| `cat` | 1496 |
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
| `chat` | 512 |
| `container_create` | 475 |


_Generated from first-party honeypot capture. CC BY 4.0._
