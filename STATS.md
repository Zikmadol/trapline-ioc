# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8960 attackers** · **2,074,802 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 556 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 537 |
| Stage-2 hosts named in payloads | 111 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15118 |
| `ssh-bruteforce` | 3009 |
| `ssh-exploit` | 1529 |
| `redis-exploit` | 551 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 508 |
| `llamacpp-abuse` | 480 |
| `litellm-key-replay` | 457 |
| `ollama-abuse` | 305 |
| `php-nemesiis` | 200 |
| `iis-nemesiis` | 163 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4666 |
| `mcp` | 1056 |
| `llamacpp` | 997 |
| `litellm` | 764 |
| `docker` | 710 |
| `vllm` | 636 |
| `ollama` | 577 |
| `redis` | 574 |
| `php` | 418 |
| `jupyter` | 408 |
| `iis` | 327 |
| `hfhub` | 280 |
| `ray` | 173 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2584 |
| `admin` | 1309 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 522 |
| `ftpuser` | 352 |
| `guest` | 331 |
| `user` | 258 |
| `ftp` | 234 |
| `config` | 215 |
| `test` | 214 |
| `bin` | 198 |
| `george` | 197 |
| `1234` | 192 |
| `anton` | 192 |
| `installer` | 192 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1454 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 866 |
| `1234` | 777 |
| `admin` | 592 |
| `12345678` | 579 |
| `12345` | 500 |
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
| `uname` | 1775 |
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
| `chat` | 511 |
| `container_create` | 475 |


_Generated from first-party honeypot capture. CC BY 4.0._
