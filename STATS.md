# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7628 attackers** · **1,933,929 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 451 |
| Used a planted canary credential | 590 |
| Seen on more than one sensor | 418 |
| Stage-2 hosts named in payloads | 92 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14791 |
| `ssh-bruteforce` | 2579 |
| `ssh-exploit` | 1550 |
| `mcp-abuse` | 491 |
| `llamacpp-abuse` | 436 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 380 |
| `redis-exploit` | 326 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 105 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4223 |
| `mcp` | 952 |
| `llamacpp` | 851 |
| `litellm` | 624 |
| `vllm` | 536 |
| `docker` | 520 |
| `ollama` | 480 |
| `redis` | 345 |
| `jupyter` | 315 |
| `php` | 259 |
| `hfhub` | 211 |
| `ray` | 146 |
| `iis` | 138 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2365 |
| `admin` | 1111 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 472 |
| `guest` | 305 |
| `ftpuser` | 300 |
| `user` | 237 |
| `ftp` | 212 |
| `config` | 196 |
| `test` | 180 |
| `george` | 176 |
| `bin` | 175 |
| `1234` | 173 |
| `anton` | 172 |
| `installer` | 172 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1223 |
| `345gs5662d34` | 1102 |
| `3245gs5662d34` | 1095 |
| `123` | 726 |
| `1234` | 642 |
| `admin` | 542 |
| `12345678` | 510 |
| `12345` | 431 |
| `admin123` | 332 |
| `1` | 328 |
| `P@ssw0rd` | 315 |
| `1111` | 216 |
| `admin@123` | 200 |
| `abc123` | 196 |
| `abcd1234` | 196 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1729 |
| `cat` | 1464 |
| `echo` | 1458 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 928 |
| `chat` | 424 |
| `container_create` | 339 |


_Generated from first-party honeypot capture. CC BY 4.0._
