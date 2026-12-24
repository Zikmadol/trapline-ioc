# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7778 attackers** · **1,947,804 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 456 |
| Used a planted canary credential | 591 |
| Seen on more than one sensor | 424 |
| Stage-2 hosts named in payloads | 94 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14797 |
| `ssh-bruteforce` | 2612 |
| `ssh-exploit` | 1543 |
| `mcp-abuse` | 494 |
| `llamacpp-abuse` | 440 |
| `litellm-key-replay` | 433 |
| `docker-abuse` | 389 |
| `redis-exploit` | 337 |
| `ollama-abuse` | 258 |
| `php-nemesiis` | 109 |
| `jupyter-abuse` | 92 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4253 |
| `mcp` | 963 |
| `llamacpp` | 861 |
| `litellm` | 674 |
| `docker` | 559 |
| `vllm` | 542 |
| `ollama` | 484 |
| `redis` | 355 |
| `jupyter` | 323 |
| `php` | 265 |
| `hfhub` | 217 |
| `iis` | 150 |
| `ray` | 147 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2393 |
| `admin` | 1143 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 306 |
| `ftpuser` | 301 |
| `user` | 237 |
| `ftp` | 213 |
| `config` | 197 |
| `test` | 180 |
| `george` | 177 |
| `bin` | 176 |
| `1234` | 174 |
| `anton` | 173 |
| `installer` | 173 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1226 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 726 |
| `1234` | 673 |
| `admin` | 544 |
| `12345678` | 511 |
| `12345` | 432 |
| `admin123` | 333 |
| `1` | 331 |
| `P@ssw0rd` | 316 |
| `1111` | 217 |
| `admin@123` | 201 |
| `abc123` | 197 |
| `abcd1234` | 197 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1730 |
| `cat` | 1465 |
| `echo` | 1460 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 933 |
| `chat` | 429 |
| `container_create` | 348 |


_Generated from first-party honeypot capture. CC BY 4.0._
