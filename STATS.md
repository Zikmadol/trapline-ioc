# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7554 attackers** · **6,417,547 hostile actions** · covering 88 day(s) through 2026-12-09

| signal | count |
|---|---|
| GPU / AI-hardware probing | 396 |
| Used a planted canary credential | 367 |
| Seen on more than one sensor | 628 |
| Stage-2 hosts named in payloads | 88 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14078 |
| `ssh-bruteforce` | 2210 |
| `ssh-exploit` | 1524 |
| `redis-exploit` | 1506 |
| `mcp-abuse` | 417 |
| `llamacpp-abuse` | 365 |
| `litellm-key-replay` | 331 |
| `docker-abuse` | 288 |
| `ollama-abuse` | 205 |
| `jupyter-abuse` | 70 |
| `litellm-abuse` | 49 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3942 |
| `redis` | 1547 |
| `mcp` | 953 |
| `llamacpp` | 878 |
| `litellm` | 627 |
| `vllm` | 614 |
| `docker` | 477 |
| `jupyter` | 437 |
| `ollama` | 378 |
| `hfhub` | 340 |
| `php` | 259 |
| `ray` | 99 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2165 |
| `345gs5662d34` | 1109 |
| `admin` | 1033 |
| `ubuntu` | 450 |
| `guest` | 269 |
| `ftpuser` | 268 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 178 |
| `config` | 163 |
| `george` | 146 |
| `bin` | 144 |
| `1234` | 142 |
| `anton` | 141 |
| `installer` | 141 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1128 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 680 |
| `1234` | 579 |
| `admin` | 475 |
| `12345678` | 446 |
| `12345` | 396 |
| `1` | 317 |
| `admin123` | 295 |
| `P@ssw0rd` | 284 |
| `password` | 183 |
| `1111` | 181 |
| `admin@123` | 168 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1688 |
| `cd` | 1442 |
| `cat` | 1438 |
| `echo` | 1424 |
| `crontab` | 1363 |
| `lscpu` | 1355 |
| `ls` | 1242 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1103 |
| `PING` | 907 |
| `canary_env` | 807 |


_Generated from first-party honeypot capture. CC BY 4.0._
