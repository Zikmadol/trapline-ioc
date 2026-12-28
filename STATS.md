# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8406 attackers** · **2,013,877 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 526 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 479 |
| Stage-2 hosts named in payloads | 102 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14892 |
| `ssh-bruteforce` | 2827 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 507 |
| `llamacpp-abuse` | 465 |
| `docker-abuse` | 461 |
| `litellm-key-replay` | 444 |
| `redis-exploit` | 435 |
| `ollama-abuse` | 287 |
| `php-nemesiis` | 161 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 101 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4478 |
| `mcp` | 1021 |
| `llamacpp` | 945 |
| `litellm` | 726 |
| `docker` | 643 |
| `vllm` | 599 |
| `ollama` | 536 |
| `redis` | 457 |
| `jupyter` | 378 |
| `php` | 342 |
| `hfhub` | 247 |
| `iis` | 232 |
| `ray` | 162 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2491 |
| `admin` | 1208 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 325 |
| `guest` | 319 |
| `user` | 243 |
| `ftp` | 224 |
| `config` | 208 |
| `bin` | 189 |
| `george` | 189 |
| `test` | 188 |
| `1234` | 185 |
| `anton` | 185 |
| `installer` | 185 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1348 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 804 |
| `1234` | 717 |
| `admin` | 567 |
| `12345678` | 537 |
| `12345` | 459 |
| `1` | 359 |
| `admin123` | 345 |
| `P@ssw0rd` | 340 |
| `1111` | 229 |
| `admin@123` | 213 |
| `abc123` | 208 |
| `abcd1234` | 207 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1760 |
| `cat` | 1489 |
| `echo` | 1488 |
| `cd` | 1452 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1265 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 986 |
| `chat` | 474 |
| `container_create` | 428 |


_Generated from first-party honeypot capture. CC BY 4.0._
