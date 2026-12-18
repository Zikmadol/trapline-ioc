# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7023 attackers** · **1,895,779 hostile actions** · covering 97 day(s) through 2026-12-18

| signal | count |
|---|---|
| GPU / AI-hardware probing | 423 |
| Used a planted canary credential | 513 |
| Seen on more than one sensor | 369 |
| Stage-2 hosts named in payloads | 72 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14646 |
| `ssh-bruteforce` | 2442 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 477 |
| `llamacpp-abuse` | 415 |
| `litellm-key-replay` | 365 |
| `docker-abuse` | 337 |
| `redis-exploit` | 249 |
| `ollama-abuse` | 239 |
| `jupyter-abuse` | 82 |
| `litellm-abuse` | 56 |
| `php-nemesiis` | 56 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4050 |
| `mcp` | 887 |
| `llamacpp` | 772 |
| `litellm` | 568 |
| `vllm` | 476 |
| `docker` | 454 |
| `ollama` | 385 |
| `jupyter` | 270 |
| `redis` | 263 |
| `hfhub` | 182 |
| `php` | 172 |
| `ray` | 118 |
| `iis` | 35 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2233 |
| `345gs5662d34` | 1109 |
| `admin` | 1079 |
| `ubuntu` | 468 |
| `guest` | 294 |
| `ftpuser` | 290 |
| `user` | 234 |
| `ftp` | 202 |
| `config` | 186 |
| `test` | 180 |
| `george` | 166 |
| `bin` | 165 |
| `1234` | 163 |
| `anton` | 162 |
| `installer` | 162 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1177 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 605 |
| `admin` | 523 |
| `12345678` | 468 |
| `12345` | 421 |
| `1` | 323 |
| `admin123` | 321 |
| `P@ssw0rd` | 305 |
| `1111` | 204 |
| `admin@123` | 190 |
| `password` | 188 |
| `abc123` | 186 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1708 |
| `cat` | 1448 |
| `cd` | 1445 |
| `echo` | 1439 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1252 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 882 |
| `chat` | 352 |
| `container_create` | 292 |


_Generated from first-party honeypot capture. CC BY 4.0._
