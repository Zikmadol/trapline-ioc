# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7550 attackers** · **1,927,518 hostile actions** · covering 101 day(s) through 2026-12-22

| signal | count |
|---|---|
| GPU / AI-hardware probing | 447 |
| Used a planted canary credential | 577 |
| Seen on more than one sensor | 413 |
| Stage-2 hosts named in payloads | 91 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14772 |
| `ssh-bruteforce` | 2559 |
| `ssh-exploit` | 1544 |
| `mcp-abuse` | 490 |
| `llamacpp-abuse` | 435 |
| `litellm-key-replay` | 388 |
| `docker-abuse` | 377 |
| `redis-exploit` | 318 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 102 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4192 |
| `mcp` | 948 |
| `llamacpp` | 848 |
| `litellm` | 620 |
| `vllm` | 532 |
| `docker` | 513 |
| `ollama` | 480 |
| `redis` | 336 |
| `jupyter` | 313 |
| `php` | 253 |
| `hfhub` | 209 |
| `ray` | 146 |
| `iis` | 113 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2337 |
| `345gs5662d34` | 1109 |
| `admin` | 1106 |
| `ubuntu` | 470 |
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
| `123456` | 1203 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1095 |
| `123` | 712 |
| `1234` | 628 |
| `admin` | 538 |
| `12345678` | 491 |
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
| `uname` | 1723 |
| `cat` | 1460 |
| `echo` | 1453 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1259 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 926 |
| `chat` | 423 |
| `container_create` | 336 |


_Generated from first-party honeypot capture. CC BY 4.0._
