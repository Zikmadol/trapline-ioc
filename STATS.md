# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7990 attackers** · **1,971,020 hostile actions** · covering 104 day(s) through 2026-12-25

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
| `ssh-bruteforce` | 2693 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 447 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 410 |
| `redis-exploit` | 375 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 121 |
| `jupyter-abuse` | 94 |
| `iis-nemesiis` | 85 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4329 |
| `mcp` | 976 |
| `llamacpp` | 882 |
| `litellm` | 688 |
| `docker` | 585 |
| `vllm` | 562 |
| `ollama` | 497 |
| `redis` | 395 |
| `jupyter` | 340 |
| `php` | 283 |
| `hfhub` | 228 |
| `iis` | 177 |
| `ray` | 151 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2457 |
| `admin` | 1148 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 309 |
| `ftpuser` | 304 |
| `user` | 237 |
| `ftp` | 216 |
| `config` | 200 |
| `test` | 180 |
| `george` | 180 |
| `bin` | 179 |
| `1234` | 177 |
| `anton` | 176 |
| `installer` | 176 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1236 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 734 |
| `1234` | 676 |
| `admin` | 550 |
| `12345678` | 514 |
| `12345` | 435 |
| `admin123` | 336 |
| `1` | 331 |
| `P@ssw0rd` | 318 |
| `1111` | 220 |
| `admin@123` | 204 |
| `abc123` | 200 |
| `abcd1234` | 199 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1734 |
| `cat` | 1468 |
| `echo` | 1463 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 942 |
| `chat` | 439 |
| `container_create` | 370 |


_Generated from first-party honeypot capture. CC BY 4.0._
