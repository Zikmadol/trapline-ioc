# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8081 attackers** · **1,980,943 hostile actions** · covering 105 day(s) through 2026-12-26

| signal | count |
|---|---|
| GPU / AI-hardware probing | 488 |
| Used a planted canary credential | 629 |
| Seen on more than one sensor | 453 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14856 |
| `ssh-bruteforce` | 2721 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 498 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 435 |
| `docker-abuse` | 426 |
| `redis-exploit` | 389 |
| `ollama-abuse` | 267 |
| `php-nemesiis` | 129 |
| `jupyter-abuse` | 98 |
| `iis-nemesiis` | 86 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4363 |
| `mcp` | 988 |
| `llamacpp` | 900 |
| `litellm` | 693 |
| `docker` | 601 |
| `vllm` | 576 |
| `ollama` | 508 |
| `redis` | 409 |
| `jupyter` | 351 |
| `php` | 296 |
| `hfhub` | 233 |
| `iis` | 190 |
| `ray` | 153 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2451 |
| `admin` | 1153 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 311 |
| `ftpuser` | 306 |
| `user` | 234 |
| `ftp` | 218 |
| `config` | 202 |
| `george` | 183 |
| `test` | 181 |
| `bin` | 181 |
| `1234` | 179 |
| `anton` | 179 |
| `guest1` | 178 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1268 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 759 |
| `1234` | 678 |
| `admin` | 553 |
| `12345678` | 516 |
| `12345` | 437 |
| `admin123` | 337 |
| `1` | 331 |
| `P@ssw0rd` | 320 |
| `1111` | 222 |
| `admin@123` | 206 |
| `abc123` | 202 |
| `abcd1234` | 201 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1742 |
| `cat` | 1476 |
| `echo` | 1472 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 952 |
| `chat` | 445 |
| `container_create` | 385 |


_Generated from first-party honeypot capture. CC BY 4.0._
