# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7999 attackers** · **1,971,691 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 478 |
| Used a planted canary credential | 620 |
| Seen on more than one sensor | 443 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14837 |
| `ssh-bruteforce` | 2699 |
| `ssh-exploit` | 1531 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 448 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 411 |
| `redis-exploit` | 375 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 122 |
| `jupyter-abuse` | 95 |
| `iis-nemesiis` | 85 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4334 |
| `mcp` | 977 |
| `llamacpp` | 883 |
| `litellm` | 688 |
| `docker` | 586 |
| `vllm` | 563 |
| `ollama` | 497 |
| `redis` | 395 |
| `jupyter` | 341 |
| `php` | 284 |
| `hfhub` | 228 |
| `iis` | 178 |
| `ray` | 151 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2456 |
| `admin` | 1149 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 310 |
| `ftpuser` | 305 |
| `user` | 237 |
| `ftp` | 217 |
| `config` | 201 |
| `george` | 181 |
| `test` | 180 |
| `bin` | 180 |
| `1234` | 178 |
| `anton` | 177 |
| `installer` | 177 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1244 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 738 |
| `1234` | 677 |
| `admin` | 551 |
| `12345678` | 515 |
| `12345` | 436 |
| `admin123` | 337 |
| `1` | 331 |
| `P@ssw0rd` | 319 |
| `1111` | 221 |
| `admin@123` | 205 |
| `abc123` | 201 |
| `abcd1234` | 200 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1736 |
| `cat` | 1470 |
| `echo` | 1465 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 944 |
| `chat` | 439 |
| `container_create` | 371 |


_Generated from first-party honeypot capture. CC BY 4.0._
