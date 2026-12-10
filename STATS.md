# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7756 attackers** · **6,479,287 hostile actions** · covering 89 day(s) through 2026-12-10

| signal | count |
|---|---|
| GPU / AI-hardware probing | 401 |
| Used a planted canary credential | 380 |
| Seen on more than one sensor | 640 |
| Stage-2 hosts named in payloads | 92 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14145 |
| `ssh-bruteforce` | 2345 |
| `redis-exploit` | 1529 |
| `ssh-exploit` | 1526 |
| `mcp-abuse` | 419 |
| `llamacpp-abuse` | 368 |
| `litellm-key-replay` | 334 |
| `docker-abuse` | 290 |
| `ollama-abuse` | 209 |
| `jupyter-abuse` | 72 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4081 |
| `redis` | 1572 |
| `mcp` | 968 |
| `llamacpp` | 892 |
| `litellm` | 640 |
| `vllm` | 623 |
| `docker` | 484 |
| `jupyter` | 449 |
| `ollama` | 388 |
| `hfhub` | 350 |
| `php` | 264 |
| `ray` | 109 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2180 |
| `345gs5662d34` | 1109 |
| `admin` | 1040 |
| `ubuntu` | 460 |
| `guest` | 272 |
| `ftpuser` | 270 |
| `user` | 231 |
| `ftp` | 181 |
| `test` | 180 |
| `config` | 165 |
| `george` | 147 |
| `bin` | 146 |
| `1234` | 144 |
| `anton` | 143 |
| `installer` | 143 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1143 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 694 |
| `1234` | 582 |
| `admin` | 481 |
| `12345678` | 448 |
| `12345` | 400 |
| `1` | 317 |
| `admin123` | 297 |
| `P@ssw0rd` | 287 |
| `password` | 184 |
| `1111` | 183 |
| `admin@123` | 170 |
| `abcd1234` | 166 |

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
| `INFO` | 1117 |
| `PING` | 917 |
| `canary_env` | 817 |


_Generated from first-party honeypot capture. CC BY 4.0._
