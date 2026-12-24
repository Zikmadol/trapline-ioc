# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7854 attackers** · **1,955,893 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 460 |
| Used a planted canary credential | 610 |
| Seen on more than one sensor | 429 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14823 |
| `ssh-bruteforce` | 2647 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 444 |
| `litellm-key-replay` | 434 |
| `docker-abuse` | 393 |
| `redis-exploit` | 345 |
| `ollama-abuse` | 259 |
| `php-nemesiis` | 111 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 78 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4284 |
| `mcp` | 968 |
| `llamacpp` | 869 |
| `litellm` | 677 |
| `docker` | 567 |
| `vllm` | 547 |
| `ollama` | 488 |
| `redis` | 363 |
| `jupyter` | 328 |
| `php` | 269 |
| `hfhub` | 220 |
| `iis` | 161 |
| `ray` | 148 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2422 |
| `admin` | 1144 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 307 |
| `ftpuser` | 302 |
| `user` | 237 |
| `ftp` | 214 |
| `config` | 198 |
| `test` | 180 |
| `george` | 178 |
| `bin` | 177 |
| `1234` | 175 |
| `anton` | 174 |
| `installer` | 174 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1227 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 727 |
| `1234` | 674 |
| `admin` | 546 |
| `12345678` | 512 |
| `12345` | 433 |
| `admin123` | 334 |
| `1` | 331 |
| `P@ssw0rd` | 317 |
| `1111` | 218 |
| `admin@123` | 202 |
| `abc123` | 198 |
| `abcd1234` | 197 |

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
| `canary_env` | 937 |
| `chat` | 430 |
| `container_create` | 353 |


_Generated from first-party honeypot capture. CC BY 4.0._
