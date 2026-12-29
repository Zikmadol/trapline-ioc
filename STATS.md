# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8450 attackers** · **2,017,260 hostile actions** · covering 108 day(s) through 2026-12-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 529 |
| Used a planted canary credential | 639 |
| Seen on more than one sensor | 482 |
| Stage-2 hosts named in payloads | 103 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14895 |
| `ssh-bruteforce` | 2849 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 507 |
| `llamacpp-abuse` | 466 |
| `docker-abuse` | 464 |
| `litellm-key-replay` | 446 |
| `redis-exploit` | 446 |
| `ollama-abuse` | 288 |
| `php-nemesiis` | 164 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 101 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4498 |
| `mcp` | 1023 |
| `llamacpp` | 951 |
| `litellm` | 731 |
| `docker` | 648 |
| `vllm` | 602 |
| `ollama` | 541 |
| `redis` | 469 |
| `jupyter` | 380 |
| `php` | 348 |
| `hfhub` | 252 |
| `iis` | 233 |
| `ray` | 163 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2497 |
| `admin` | 1221 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 328 |
| `guest` | 320 |
| `user` | 241 |
| `ftp` | 225 |
| `config` | 209 |
| `bin` | 190 |
| `george` | 190 |
| `test` | 189 |
| `1234` | 186 |
| `anton` | 186 |
| `installer` | 186 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1356 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1092 |
| `123` | 808 |
| `1234` | 724 |
| `admin` | 570 |
| `12345678` | 541 |
| `12345` | 463 |
| `1` | 361 |
| `admin123` | 346 |
| `P@ssw0rd` | 340 |
| `1111` | 231 |
| `admin@123` | 214 |
| `abc123` | 209 |
| `abcd1234` | 208 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1762 |
| `cat` | 1490 |
| `echo` | 1489 |
| `cd` | 1453 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1266 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 988 |
| `chat` | 476 |
| `container_create` | 433 |


_Generated from first-party honeypot capture. CC BY 4.0._
