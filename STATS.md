# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8235 attackers** · **1,996,831 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 504 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 466 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14873 |
| `ssh-bruteforce` | 2757 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 456 |
| `litellm-key-replay` | 443 |
| `docker-abuse` | 439 |
| `redis-exploit` | 408 |
| `ollama-abuse` | 281 |
| `php-nemesiis` | 151 |
| `jupyter-abuse` | 107 |
| `iis-nemesiis` | 91 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4406 |
| `mcp` | 1010 |
| `llamacpp` | 930 |
| `litellm` | 718 |
| `docker` | 616 |
| `vllm` | 592 |
| `ollama` | 526 |
| `redis` | 428 |
| `jupyter` | 371 |
| `php` | 323 |
| `hfhub` | 240 |
| `iis` | 214 |
| `ray` | 157 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2451 |
| `admin` | 1173 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 474 |
| `guest` | 314 |
| `ftpuser` | 312 |
| `user` | 239 |
| `ftp` | 221 |
| `config` | 205 |
| `george` | 186 |
| `bin` | 185 |
| `1234` | 182 |
| `anton` | 182 |
| `test` | 181 |
| `guest1` | 181 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1306 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 776 |
| `1234` | 687 |
| `admin` | 559 |
| `12345678` | 528 |
| `12345` | 443 |
| `admin123` | 341 |
| `1` | 333 |
| `P@ssw0rd` | 333 |
| `1111` | 225 |
| `admin@123` | 209 |
| `abc123` | 205 |
| `abcd1234` | 204 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1751 |
| `cat` | 1482 |
| `echo` | 1480 |
| `cd` | 1449 |
| `crontab` | 1374 |
| `lscpu` | 1367 |
| `ls` | 1262 |
| `free` | 1238 |
| `whoami` | 1233 |
| `df` | 1231 |
| `top` | 1229 |
| `w` | 1228 |
| `canary_env` | 977 |
| `chat` | 462 |
| `container_create` | 400 |


_Generated from first-party honeypot capture. CC BY 4.0._
