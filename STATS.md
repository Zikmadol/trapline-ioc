# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8397 attackers** · **2,013,565 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 524 |
| Used a planted canary credential | 637 |
| Seen on more than one sensor | 479 |
| Stage-2 hosts named in payloads | 102 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14888 |
| `ssh-bruteforce` | 2822 |
| `ssh-exploit` | 1537 |
| `mcp-abuse` | 507 |
| `llamacpp-abuse` | 464 |
| `docker-abuse` | 460 |
| `litellm-key-replay` | 444 |
| `redis-exploit` | 435 |
| `ollama-abuse` | 287 |
| `php-nemesiis` | 161 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 100 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4472 |
| `mcp` | 1021 |
| `llamacpp` | 944 |
| `litellm` | 726 |
| `docker` | 642 |
| `vllm` | 599 |
| `ollama` | 536 |
| `redis` | 457 |
| `jupyter` | 378 |
| `php` | 342 |
| `hfhub` | 247 |
| `iis` | 231 |
| `ray` | 162 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2490 |
| `admin` | 1203 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 487 |
| `ftpuser` | 325 |
| `guest` | 319 |
| `user` | 242 |
| `ftp` | 224 |
| `config` | 208 |
| `bin` | 189 |
| `george` | 189 |
| `test` | 186 |
| `1234` | 185 |
| `anton` | 185 |
| `installer` | 185 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1347 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 802 |
| `1234` | 716 |
| `admin` | 567 |
| `12345678` | 537 |
| `12345` | 459 |
| `1` | 358 |
| `admin123` | 344 |
| `P@ssw0rd` | 340 |
| `1111` | 229 |
| `admin@123` | 213 |
| `abc123` | 208 |
| `abcd1234` | 207 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1759 |
| `cat` | 1488 |
| `echo` | 1487 |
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
| `chat` | 473 |
| `container_create` | 427 |


_Generated from first-party honeypot capture. CC BY 4.0._
