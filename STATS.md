# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7671 attackers** · **1,939,931 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 456 |
| Used a planted canary credential | 591 |
| Seen on more than one sensor | 422 |
| Stage-2 hosts named in payloads | 93 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14794 |
| `ssh-bruteforce` | 2599 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 493 |
| `llamacpp-abuse` | 440 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 384 |
| `redis-exploit` | 334 |
| `ollama-abuse` | 257 |
| `php-nemesiis` | 107 |
| `jupyter-abuse` | 91 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4241 |
| `mcp` | 960 |
| `llamacpp` | 858 |
| `litellm` | 629 |
| `vllm` | 539 |
| `docker` | 524 |
| `ollama` | 483 |
| `redis` | 352 |
| `jupyter` | 321 |
| `php` | 263 |
| `hfhub` | 216 |
| `ray` | 146 |
| `iis` | 140 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2382 |
| `admin` | 1112 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 472 |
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
| `123456` | 1224 |
| `345gs5662d34` | 1100 |
| `3245gs5662d34` | 1093 |
| `123` | 726 |
| `1234` | 643 |
| `admin` | 543 |
| `12345678` | 511 |
| `12345` | 432 |
| `admin123` | 333 |
| `1` | 329 |
| `P@ssw0rd` | 316 |
| `1111` | 217 |
| `admin@123` | 201 |
| `abc123` | 197 |
| `abcd1234` | 197 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1729 |
| `cat` | 1464 |
| `echo` | 1459 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 931 |
| `chat` | 428 |
| `container_create` | 343 |


_Generated from first-party honeypot capture. CC BY 4.0._
