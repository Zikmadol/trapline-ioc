# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7666 attackers** · **6,582,248 hostile actions** · covering 90 day(s) through 2026-12-11

| signal | count |
|---|---|
| GPU / AI-hardware probing | 405 |
| Used a planted canary credential | 425 |
| Seen on more than one sensor | 508 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14373 |
| `ssh-bruteforce` | 2364 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 1347 |
| `mcp-abuse` | 426 |
| `llamacpp-abuse` | 382 |
| `litellm-key-replay` | 336 |
| `docker-abuse` | 298 |
| `ollama-abuse` | 212 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4046 |
| `redis` | 1392 |
| `mcp` | 937 |
| `llamacpp` | 859 |
| `litellm` | 628 |
| `vllm` | 572 |
| `docker` | 456 |
| `jupyter` | 400 |
| `ollama` | 368 |
| `hfhub` | 288 |
| `php` | 179 |
| `ray` | 114 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2192 |
| `345gs5662d34` | 1109 |
| `admin` | 1047 |
| `ubuntu` | 462 |
| `guest` | 276 |
| `ftpuser` | 273 |
| `user` | 232 |
| `ftp` | 184 |
| `test` | 180 |
| `config` | 168 |
| `george` | 150 |
| `bin` | 149 |
| `1234` | 147 |
| `anton` | 146 |
| `installer` | 146 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1149 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 698 |
| `1234` | 586 |
| `admin` | 488 |
| `12345678` | 452 |
| `12345` | 404 |
| `1` | 317 |
| `admin123` | 301 |
| `P@ssw0rd` | 289 |
| `1111` | 186 |
| `password` | 185 |
| `admin@123` | 173 |
| `abcd1234` | 169 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1696 |
| `cd` | 1444 |
| `cat` | 1441 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1245 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 944 |
| `canary_env` | 838 |
| `PING` | 809 |


_Generated from first-party honeypot capture. CC BY 4.0._
