# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7937 attackers** · **1,966,811 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 473 |
| Used a planted canary credential | 615 |
| Seen on more than one sensor | 441 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14829 |
| `ssh-bruteforce` | 2676 |
| `ssh-exploit` | 1532 |
| `mcp-abuse` | 495 |
| `llamacpp-abuse` | 447 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 408 |
| `redis-exploit` | 362 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 119 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 80 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4312 |
| `mcp` | 969 |
| `llamacpp` | 877 |
| `litellm` | 685 |
| `docker` | 583 |
| `vllm` | 557 |
| `ollama` | 495 |
| `redis` | 382 |
| `jupyter` | 336 |
| `php` | 280 |
| `hfhub` | 224 |
| `iis` | 166 |
| `ray` | 149 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2446 |
| `admin` | 1146 |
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
| `123` | 729 |
| `1234` | 675 |
| `admin` | 549 |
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
| `container_create` | 367 |


_Generated from first-party honeypot capture. CC BY 4.0._
