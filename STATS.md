# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7239 attackers** · **1,904,250 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 426 |
| Used a planted canary credential | 543 |
| Seen on more than one sensor | 390 |
| Stage-2 hosts named in payloads | 79 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14707 |
| `ssh-bruteforce` | 2455 |
| `ssh-exploit` | 1548 |
| `mcp-abuse` | 486 |
| `llamacpp-abuse` | 423 |
| `litellm-key-replay` | 376 |
| `docker-abuse` | 342 |
| `redis-exploit` | 276 |
| `ollama-abuse` | 246 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 77 |
| `ollama-key-replay` | 72 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4076 |
| `mcp` | 927 |
| `llamacpp` | 815 |
| `litellm` | 596 |
| `vllm` | 511 |
| `docker` | 465 |
| `ollama` | 463 |
| `jupyter` | 298 |
| `redis` | 293 |
| `php` | 203 |
| `hfhub` | 202 |
| `ray` | 138 |
| `iis` | 85 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2244 |
| `345gs5662d34` | 1109 |
| `admin` | 1083 |
| `ubuntu` | 468 |
| `guest` | 297 |
| `ftpuser` | 293 |
| `user` | 234 |
| `ftp` | 205 |
| `config` | 189 |
| `test` | 180 |
| `george` | 169 |
| `bin` | 168 |
| `1234` | 166 |
| `anton` | 165 |
| `installer` | 165 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1183 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 609 |
| `admin` | 530 |
| `12345678` | 472 |
| `12345` | 424 |
| `1` | 325 |
| `admin123` | 324 |
| `P@ssw0rd` | 308 |
| `1111` | 208 |
| `admin@123` | 193 |
| `abc123` | 189 |
| `abcd1234` | 189 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1714 |
| `cat` | 1450 |
| `cd` | 1445 |
| `echo` | 1444 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1254 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 908 |
| `chat` | 402 |
| `container_create` | 299 |


_Generated from first-party honeypot capture. CC BY 4.0._
