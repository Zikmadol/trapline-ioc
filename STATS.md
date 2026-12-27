# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8156 attackers** · **1,987,229 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 499 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 464 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14865 |
| `ssh-bruteforce` | 2738 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 500 |
| `llamacpp-abuse` | 451 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 435 |
| `redis-exploit` | 402 |
| `ollama-abuse` | 272 |
| `php-nemesiis` | 142 |
| `jupyter-abuse` | 102 |
| `iis-nemesiis` | 88 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4381 |
| `mcp` | 1003 |
| `llamacpp` | 917 |
| `litellm` | 707 |
| `docker` | 611 |
| `vllm` | 586 |
| `ollama` | 516 |
| `redis` | 422 |
| `jupyter` | 365 |
| `php` | 313 |
| `hfhub` | 237 |
| `iis` | 203 |
| `ray` | 155 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2449 |
| `admin` | 1162 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 313 |
| `ftpuser` | 310 |
| `user` | 235 |
| `ftp` | 220 |
| `config` | 204 |
| `george` | 185 |
| `bin` | 183 |
| `1234` | 181 |
| `anton` | 181 |
| `test` | 180 |
| `guest1` | 180 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1282 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 768 |
| `1234` | 681 |
| `admin` | 557 |
| `12345678` | 523 |
| `12345` | 439 |
| `admin123` | 340 |
| `1` | 332 |
| `P@ssw0rd` | 325 |
| `1111` | 224 |
| `admin@123` | 208 |
| `abc123` | 204 |
| `abcd1234` | 203 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1745 |
| `cat` | 1477 |
| `echo` | 1474 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1236 |
| `whoami` | 1233 |
| `df` | 1231 |
| `w` | 1228 |
| `top` | 1227 |
| `canary_env` | 967 |
| `chat` | 451 |
| `container_create` | 396 |


_Generated from first-party honeypot capture. CC BY 4.0._
