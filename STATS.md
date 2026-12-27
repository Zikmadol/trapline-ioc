# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8213 attackers** · **1,990,264 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 503 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 466 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14873 |
| `ssh-bruteforce` | 2750 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 455 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 438 |
| `redis-exploit` | 407 |
| `ollama-abuse` | 279 |
| `php-nemesiis` | 149 |
| `jupyter-abuse` | 107 |
| `iis-nemesiis` | 91 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4398 |
| `mcp` | 1009 |
| `llamacpp` | 928 |
| `litellm` | 712 |
| `docker` | 615 |
| `vllm` | 591 |
| `ollama` | 523 |
| `redis` | 427 |
| `jupyter` | 371 |
| `php` | 321 |
| `hfhub` | 240 |
| `iis` | 214 |
| `ray` | 157 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2448 |
| `admin` | 1166 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 314 |
| `ftpuser` | 312 |
| `user` | 237 |
| `ftp` | 221 |
| `config` | 205 |
| `george` | 186 |
| `bin` | 185 |
| `1234` | 182 |
| `anton` | 182 |
| `guest1` | 181 |
| `installer` | 181 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1298 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 773 |
| `1234` | 687 |
| `admin` | 558 |
| `12345678` | 526 |
| `12345` | 443 |
| `admin123` | 341 |
| `1` | 332 |
| `P@ssw0rd` | 329 |
| `1111` | 225 |
| `admin@123` | 209 |
| `abc123` | 205 |
| `abcd1234` | 204 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1750 |
| `cat` | 1482 |
| `echo` | 1479 |
| `cd` | 1449 |
| `crontab` | 1373 |
| `lscpu` | 1366 |
| `ls` | 1262 |
| `free` | 1238 |
| `whoami` | 1233 |
| `df` | 1231 |
| `top` | 1229 |
| `w` | 1228 |
| `canary_env` | 976 |
| `chat` | 461 |
| `container_create` | 399 |


_Generated from first-party honeypot capture. CC BY 4.0._
