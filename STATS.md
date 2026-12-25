# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8005 attackers** · **1,976,636 hostile actions** · covering 104 day(s) through 2026-12-25

| signal | count |
|---|---|
| GPU / AI-hardware probing | 481 |
| Used a planted canary credential | 620 |
| Seen on more than one sensor | 444 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14839 |
| `ssh-bruteforce` | 2700 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 497 |
| `llamacpp-abuse` | 448 |
| `litellm-key-replay` | 438 |
| `docker-abuse` | 413 |
| `redis-exploit` | 375 |
| `ollama-abuse` | 261 |
| `php-nemesiis` | 122 |
| `jupyter-abuse` | 96 |
| `iis-nemesiis` | 85 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4337 |
| `mcp` | 978 |
| `llamacpp` | 885 |
| `litellm` | 688 |
| `docker` | 589 |
| `vllm` | 564 |
| `ollama` | 498 |
| `redis` | 395 |
| `jupyter` | 342 |
| `php` | 285 |
| `hfhub` | 228 |
| `iis` | 179 |
| `ray` | 151 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2456 |
| `admin` | 1150 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 472 |
| `guest` | 310 |
| `ftpuser` | 305 |
| `user` | 236 |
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
| `123` | 739 |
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
| `uname` | 1737 |
| `cat` | 1470 |
| `echo` | 1466 |
| `cd` | 1447 |
| `crontab` | 1372 |
| `lscpu` | 1365 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 945 |
| `chat` | 439 |
| `container_create` | 373 |


_Generated from first-party honeypot capture. CC BY 4.0._
