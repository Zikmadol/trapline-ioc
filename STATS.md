# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7523 attackers** · **1,926,074 hostile actions** · covering 101 day(s) through 2026-12-22

| signal | count |
|---|---|
| GPU / AI-hardware probing | 446 |
| Used a planted canary credential | 577 |
| Seen on more than one sensor | 411 |
| Stage-2 hosts named in payloads | 90 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14770 |
| `ssh-bruteforce` | 2547 |
| `ssh-exploit` | 1541 |
| `mcp-abuse` | 490 |
| `llamacpp-abuse` | 435 |
| `litellm-key-replay` | 388 |
| `docker-abuse` | 374 |
| `redis-exploit` | 313 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 101 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4176 |
| `mcp` | 946 |
| `llamacpp` | 845 |
| `litellm` | 619 |
| `vllm` | 528 |
| `docker` | 509 |
| `ollama` | 479 |
| `redis` | 331 |
| `jupyter` | 312 |
| `php` | 248 |
| `hfhub` | 208 |
| `ray` | 145 |
| `iis` | 111 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2325 |
| `345gs5662d34` | 1109 |
| `admin` | 1106 |
| `ubuntu` | 471 |
| `guest` | 302 |
| `ftpuser` | 298 |
| `user` | 236 |
| `ftp` | 210 |
| `config` | 194 |
| `test` | 180 |
| `george` | 174 |
| `bin` | 173 |
| `1234` | 171 |
| `anton` | 170 |
| `installer` | 170 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1195 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1096 |
| `123` | 706 |
| `1234` | 620 |
| `admin` | 538 |
| `12345678` | 482 |
| `12345` | 429 |
| `admin123` | 330 |
| `1` | 328 |
| `P@ssw0rd` | 310 |
| `1111` | 214 |
| `admin@123` | 198 |
| `abc123` | 194 |
| `abcd1234` | 194 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1720 |
| `cat` | 1457 |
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
| `canary_env` | 924 |
| `chat` | 423 |
| `container_create` | 333 |


_Generated from first-party honeypot capture. CC BY 4.0._
