# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6629 attackers** · **1,845,356 hostile actions** · covering 93 day(s) through 2026-12-14

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 444 |
| Seen on more than one sensor | 330 |
| Stage-2 hosts named in payloads | 62 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14418 |
| `ssh-bruteforce` | 2400 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 434 |
| `llamacpp-abuse` | 396 |
| `litellm-key-replay` | 350 |
| `docker-abuse` | 319 |
| `ollama-abuse` | 220 |
| `redis-exploit` | 173 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3989 |
| `mcp` | 814 |
| `llamacpp` | 711 |
| `litellm` | 524 |
| `vllm` | 435 |
| `docker` | 415 |
| `ollama` | 337 |
| `jupyter` | 240 |
| `redis` | 182 |
| `hfhub` | 152 |
| `php` | 131 |
| `ray` | 91 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2208 |
| `345gs5662d34` | 1109 |
| `admin` | 1058 |
| `ubuntu` | 466 |
| `guest` | 284 |
| `ftpuser` | 279 |
| `user` | 233 |
| `ftp` | 190 |
| `test` | 181 |
| `config` | 175 |
| `george` | 156 |
| `bin` | 155 |
| `1234` | 153 |
| `anton` | 152 |
| `installer` | 152 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1161 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 593 |
| `admin` | 498 |
| `12345678` | 457 |
| `12345` | 411 |
| `1` | 320 |
| `admin123` | 308 |
| `P@ssw0rd` | 295 |
| `1111` | 193 |
| `password` | 184 |
| `admin@123` | 179 |
| `abcd1234` | 176 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1701 |
| `cat` | 1445 |
| `cd` | 1444 |
| `echo` | 1433 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1249 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 858 |
| `chat` | 316 |
| `container_create` | 277 |


_Generated from first-party honeypot capture. CC BY 4.0._
