# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8317 attackers** · **2,008,600 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 516 |
| Used a planted canary credential | 633 |
| Seen on more than one sensor | 474 |
| Stage-2 hosts named in payloads | 101 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14884 |
| `ssh-bruteforce` | 2786 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 505 |
| `llamacpp-abuse` | 458 |
| `docker-abuse` | 452 |
| `litellm-key-replay` | 445 |
| `redis-exploit` | 422 |
| `ollama-abuse` | 286 |
| `php-nemesiis` | 156 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 96 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4435 |
| `mcp` | 1016 |
| `llamacpp` | 936 |
| `litellm` | 725 |
| `docker` | 632 |
| `vllm` | 598 |
| `ollama` | 533 |
| `redis` | 443 |
| `jupyter` | 376 |
| `php` | 331 |
| `hfhub` | 246 |
| `iis` | 225 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2469 |
| `admin` | 1187 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 477 |
| `guest` | 317 |
| `ftpuser` | 317 |
| `user` | 240 |
| `ftp` | 222 |
| `config` | 207 |
| `bin` | 187 |
| `george` | 187 |
| `test` | 186 |
| `1234` | 183 |
| `anton` | 183 |
| `installer` | 183 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1329 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 791 |
| `1234` | 704 |
| `admin` | 561 |
| `12345678` | 533 |
| `12345` | 453 |
| `1` | 347 |
| `admin123` | 342 |
| `P@ssw0rd` | 338 |
| `1111` | 226 |
| `admin@123` | 211 |
| `abc123` | 206 |
| `abcd1234` | 205 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1757 |
| `cat` | 1486 |
| `echo` | 1484 |
| `cd` | 1451 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 981 |
| `chat` | 468 |
| `container_create` | 417 |


_Generated from first-party honeypot capture. CC BY 4.0._
