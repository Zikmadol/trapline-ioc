# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7899 attackers** · **1,959,408 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 469 |
| Used a planted canary credential | 611 |
| Seen on more than one sensor | 434 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14825 |
| `ssh-bruteforce` | 2663 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 445 |
| `litellm-key-replay` | 436 |
| `docker-abuse` | 402 |
| `redis-exploit` | 354 |
| `ollama-abuse` | 259 |
| `php-nemesiis` | 116 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 79 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4300 |
| `mcp` | 969 |
| `llamacpp` | 873 |
| `litellm` | 682 |
| `docker` | 575 |
| `vllm` | 554 |
| `ollama` | 491 |
| `redis` | 373 |
| `jupyter` | 334 |
| `php` | 276 |
| `hfhub` | 222 |
| `iis` | 164 |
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
| `123` | 728 |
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
| `container_create` | 363 |


_Generated from first-party honeypot capture. CC BY 4.0._
