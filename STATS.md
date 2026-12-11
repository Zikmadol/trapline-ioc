# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7610 attackers** · **6,547,250 hostile actions** · covering 90 day(s) through 2026-12-11

| signal | count |
|---|---|
| GPU / AI-hardware probing | 404 |
| Used a planted canary credential | 411 |
| Seen on more than one sensor | 505 |
| Stage-2 hosts named in payloads | 94 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14273 |
| `ssh-bruteforce` | 2356 |
| `ssh-exploit` | 1529 |
| `redis-exploit` | 1340 |
| `mcp-abuse` | 423 |
| `llamacpp-abuse` | 374 |
| `litellm-key-replay` | 336 |
| `docker-abuse` | 295 |
| `ollama-abuse` | 211 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 51 |
| `vllm-abuse` | 48 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4032 |
| `redis` | 1385 |
| `mcp` | 925 |
| `llamacpp` | 844 |
| `litellm` | 625 |
| `vllm` | 571 |
| `docker` | 451 |
| `jupyter` | 397 |
| `ollama` | 366 |
| `hfhub` | 285 |
| `php` | 174 |
| `ray` | 113 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2185 |
| `345gs5662d34` | 1109 |
| `admin` | 1044 |
| `ubuntu` | 460 |
| `guest` | 275 |
| `ftpuser` | 272 |
| `user` | 231 |
| `ftp` | 183 |
| `test` | 180 |
| `config` | 167 |
| `george` | 149 |
| `bin` | 148 |
| `1234` | 146 |
| `anton` | 145 |
| `installer` | 145 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1147 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 696 |
| `1234` | 584 |
| `admin` | 485 |
| `12345678` | 450 |
| `12345` | 402 |
| `1` | 317 |
| `admin123` | 300 |
| `P@ssw0rd` | 287 |
| `1111` | 185 |
| `password` | 184 |
| `admin@123` | 172 |
| `abcd1234` | 168 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1694 |
| `cd` | 1443 |
| `cat` | 1440 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1357 |
| `ls` | 1243 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 938 |
| `canary_env` | 824 |
| `PING` | 805 |


_Generated from first-party honeypot capture. CC BY 4.0._
