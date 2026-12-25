# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7944 attackers** · **1,967,335 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 474 |
| Used a planted canary credential | 615 |
| Seen on more than one sensor | 441 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14829 |
| `ssh-bruteforce` | 2681 |
| `ssh-exploit` | 1531 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 447 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 409 |
| `redis-exploit` | 363 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 119 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 80 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4316 |
| `mcp` | 970 |
| `llamacpp` | 878 |
| `litellm` | 686 |
| `docker` | 584 |
| `vllm` | 558 |
| `ollama` | 495 |
| `redis` | 383 |
| `jupyter` | 337 |
| `php` | 280 |
| `hfhub` | 225 |
| `iis` | 168 |
| `ray` | 149 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2450 |
| `admin` | 1147 |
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
| `123456` | 1229 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 729 |
| `1234` | 676 |
| `admin` | 551 |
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
| `uname` | 1732 |
| `cat` | 1466 |
| `echo` | 1461 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 941 |
| `chat` | 438 |
| `container_create` | 368 |


_Generated from first-party honeypot capture. CC BY 4.0._
