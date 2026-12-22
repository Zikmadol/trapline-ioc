# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7479 attackers** · **1,924,788 hostile actions** · covering 101 day(s) through 2026-12-22

| signal | count |
|---|---|
| GPU / AI-hardware probing | 431 |
| Used a planted canary credential | 569 |
| Seen on more than one sensor | 410 |
| Stage-2 hosts named in payloads | 90 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14761 |
| `ssh-bruteforce` | 2536 |
| `ssh-exploit` | 1540 |
| `mcp-abuse` | 490 |
| `llamacpp-abuse` | 433 |
| `litellm-key-replay` | 388 |
| `docker-abuse` | 360 |
| `redis-exploit` | 312 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 100 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4163 |
| `mcp` | 945 |
| `llamacpp` | 841 |
| `litellm` | 618 |
| `vllm` | 527 |
| `docker` | 494 |
| `ollama` | 478 |
| `redis` | 330 |
| `jupyter` | 312 |
| `php` | 246 |
| `hfhub` | 208 |
| `ray` | 145 |
| `iis` | 105 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2318 |
| `345gs5662d34` | 1109 |
| `admin` | 1105 |
| `ubuntu` | 470 |
| `guest` | 301 |
| `ftpuser` | 297 |
| `user` | 236 |
| `ftp` | 209 |
| `config` | 193 |
| `test` | 180 |
| `george` | 173 |
| `bin` | 172 |
| `1234` | 170 |
| `anton` | 169 |
| `installer` | 169 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1191 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1096 |
| `123` | 703 |
| `1234` | 614 |
| `admin` | 537 |
| `12345678` | 478 |
| `12345` | 428 |
| `admin123` | 329 |
| `1` | 326 |
| `P@ssw0rd` | 309 |
| `1111` | 213 |
| `admin@123` | 197 |
| `abc123` | 193 |
| `abcd1234` | 193 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1720 |
| `cat` | 1456 |
| `echo` | 1450 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1257 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 922 |
| `chat` | 421 |
| `container_create` | 319 |


_Generated from first-party honeypot capture. CC BY 4.0._
