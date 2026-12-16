# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6836 attackers** · **1,887,663 hostile actions** · covering 95 day(s) through 2026-12-16

| signal | count |
|---|---|
| GPU / AI-hardware probing | 417 |
| Used a planted canary credential | 473 |
| Seen on more than one sensor | 351 |
| Stage-2 hosts named in payloads | 65 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14557 |
| `ssh-bruteforce` | 2421 |
| `ssh-exploit` | 1543 |
| `mcp-abuse` | 466 |
| `llamacpp-abuse` | 403 |
| `litellm-key-replay` | 356 |
| `docker-abuse` | 331 |
| `ollama-abuse` | 234 |
| `redis-exploit` | 215 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 57 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4022 |
| `mcp` | 859 |
| `llamacpp` | 732 |
| `litellm` | 542 |
| `vllm` | 451 |
| `docker` | 434 |
| `ollama` | 364 |
| `jupyter` | 251 |
| `redis` | 227 |
| `hfhub` | 166 |
| `php` | 152 |
| `ray` | 109 |
| `iis` | 3 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2221 |
| `345gs5662d34` | 1109 |
| `admin` | 1068 |
| `ubuntu` | 467 |
| `guest` | 289 |
| `ftpuser` | 285 |
| `user` | 234 |
| `ftp` | 196 |
| `test` | 181 |
| `config` | 181 |
| `george` | 161 |
| `bin` | 160 |
| `1234` | 158 |
| `anton` | 157 |
| `installer` | 157 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1168 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 599 |
| `admin` | 509 |
| `12345678` | 462 |
| `12345` | 416 |
| `1` | 323 |
| `admin123` | 315 |
| `P@ssw0rd` | 300 |
| `1111` | 198 |
| `password` | 185 |
| `admin@123` | 185 |
| `abcd1234` | 181 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1705 |
| `cat` | 1447 |
| `cd` | 1445 |
| `echo` | 1438 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1251 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 873 |
| `chat` | 334 |
| `container_create` | 287 |


_Generated from first-party honeypot capture. CC BY 4.0._
