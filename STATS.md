# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7265 attackers** · **1,905,464 hostile actions** · covering 99 day(s) through 2026-12-20

| signal | count |
|---|---|
| GPU / AI-hardware probing | 426 |
| Used a planted canary credential | 546 |
| Seen on more than one sensor | 392 |
| Stage-2 hosts named in payloads | 82 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14710 |
| `ssh-bruteforce` | 2456 |
| `ssh-exploit` | 1548 |
| `mcp-abuse` | 486 |
| `llamacpp-abuse` | 425 |
| `litellm-key-replay` | 377 |
| `docker-abuse` | 344 |
| `redis-exploit` | 283 |
| `ollama-abuse` | 247 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 81 |
| `ollama-key-replay` | 72 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4078 |
| `mcp` | 930 |
| `llamacpp` | 819 |
| `litellm` | 598 |
| `vllm` | 513 |
| `docker` | 467 |
| `ollama` | 464 |
| `redis` | 300 |
| `jupyter` | 299 |
| `php` | 207 |
| `hfhub` | 203 |
| `ray` | 138 |
| `iis` | 88 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2246 |
| `345gs5662d34` | 1109 |
| `admin` | 1084 |
| `ubuntu` | 468 |
| `guest` | 298 |
| `ftpuser` | 293 |
| `user` | 235 |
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
| `123456` | 1185 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 610 |
| `admin` | 531 |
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
| `canary_env` | 909 |
| `chat` | 404 |
| `container_create` | 301 |


_Generated from first-party honeypot capture. CC BY 4.0._
