# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7891 attackers** · **1,959,212 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 468 |
| Used a planted canary credential | 611 |
| Seen on more than one sensor | 433 |
| Stage-2 hosts named in payloads | 96 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14825 |
| `ssh-bruteforce` | 2663 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 445 |
| `litellm-key-replay` | 436 |
| `docker-abuse` | 400 |
| `redis-exploit` | 352 |
| `ollama-abuse` | 259 |
| `php-nemesiis` | 115 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 79 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4299 |
| `mcp` | 968 |
| `llamacpp` | 871 |
| `litellm` | 680 |
| `docker` | 573 |
| `vllm` | 552 |
| `ollama` | 489 |
| `redis` | 371 |
| `jupyter` | 332 |
| `php` | 274 |
| `hfhub` | 221 |
| `iis` | 163 |
| `ray` | 148 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2435 |
| `admin` | 1145 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 308 |
| `ftpuser` | 303 |
| `user` | 237 |
| `ftp` | 215 |
| `config` | 199 |
| `test` | 180 |
| `george` | 179 |
| `bin` | 178 |
| `1234` | 176 |
| `anton` | 175 |
| `installer` | 175 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1228 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 727 |
| `1234` | 675 |
| `admin` | 547 |
| `12345678` | 513 |
| `12345` | 434 |
| `admin123` | 335 |
| `1` | 331 |
| `P@ssw0rd` | 317 |
| `1111` | 219 |
| `admin@123` | 203 |
| `abc123` | 199 |
| `abcd1234` | 198 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1731 |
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
| `canary_env` | 940 |
| `chat` | 433 |
| `container_create` | 361 |


_Generated from first-party honeypot capture. CC BY 4.0._
