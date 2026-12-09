# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7634 attackers** · **6,448,364 hostile actions** · covering 88 day(s) through 2026-12-09

| signal | count |
|---|---|
| GPU / AI-hardware probing | 398 |
| Used a planted canary credential | 376 |
| Seen on more than one sensor | 630 |
| Stage-2 hosts named in payloads | 90 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14122 |
| `ssh-bruteforce` | 2251 |
| `ssh-exploit` | 1526 |
| `redis-exploit` | 1518 |
| `mcp-abuse` | 418 |
| `llamacpp-abuse` | 368 |
| `litellm-key-replay` | 333 |
| `docker-abuse` | 288 |
| `ollama-abuse` | 206 |
| `jupyter-abuse` | 71 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3985 |
| `redis` | 1560 |
| `mcp` | 961 |
| `llamacpp` | 891 |
| `litellm` | 636 |
| `vllm` | 622 |
| `docker` | 477 |
| `jupyter` | 444 |
| `ollama` | 380 |
| `hfhub` | 349 |
| `php` | 263 |
| `ray` | 103 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2171 |
| `345gs5662d34` | 1109 |
| `admin` | 1035 |
| `ubuntu` | 454 |
| `guest` | 270 |
| `ftpuser` | 268 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 179 |
| `config` | 163 |
| `george` | 146 |
| `bin` | 144 |
| `1234` | 142 |
| `anton` | 141 |
| `installer` | 141 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1134 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 685 |
| `1234` | 580 |
| `admin` | 476 |
| `12345678` | 446 |
| `12345` | 396 |
| `1` | 317 |
| `admin123` | 295 |
| `P@ssw0rd` | 284 |
| `password` | 184 |
| `1111` | 181 |
| `admin@123` | 168 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1691 |
| `cd` | 1442 |
| `cat` | 1438 |
| `echo` | 1427 |
| `crontab` | 1365 |
| `lscpu` | 1357 |
| `ls` | 1242 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1110 |
| `PING` | 915 |
| `canary_env` | 814 |


_Generated from first-party honeypot capture. CC BY 4.0._
