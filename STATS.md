# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7069 attackers** · **1,896,914 hostile actions** · covering 97 day(s) through 2026-12-18

| signal | count |
|---|---|
| GPU / AI-hardware probing | 424 |
| Used a planted canary credential | 516 |
| Seen on more than one sensor | 372 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14666 |
| `ssh-bruteforce` | 2444 |
| `ssh-exploit` | 1546 |
| `mcp-abuse` | 482 |
| `llamacpp-abuse` | 419 |
| `litellm-key-replay` | 372 |
| `docker-abuse` | 341 |
| `redis-exploit` | 254 |
| `ollama-abuse` | 241 |
| `jupyter-abuse` | 85 |
| `php-nemesiis` | 59 |
| `litellm-abuse` | 56 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4056 |
| `mcp` | 901 |
| `llamacpp` | 789 |
| `litellm` | 580 |
| `vllm` | 480 |
| `docker` | 458 |
| `ollama` | 396 |
| `jupyter` | 282 |
| `redis` | 269 |
| `hfhub` | 194 |
| `php` | 177 |
| `ray` | 127 |
| `iis` | 53 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2236 |
| `345gs5662d34` | 1109 |
| `admin` | 1080 |
| `ubuntu` | 468 |
| `guest` | 295 |
| `ftpuser` | 291 |
| `user` | 234 |
| `ftp` | 203 |
| `config` | 187 |
| `test` | 180 |
| `george` | 167 |
| `bin` | 166 |
| `1234` | 164 |
| `anton` | 163 |
| `installer` | 163 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1178 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 606 |
| `admin` | 524 |
| `12345678` | 469 |
| `12345` | 422 |
| `1` | 323 |
| `admin123` | 322 |
| `P@ssw0rd` | 306 |
| `1111` | 205 |
| `admin@123` | 191 |
| `password` | 188 |
| `abc123` | 187 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1710 |
| `cat` | 1449 |
| `cd` | 1445 |
| `echo` | 1440 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1253 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 896 |
| `chat` | 356 |
| `container_create` | 296 |


_Generated from first-party honeypot capture. CC BY 4.0._
