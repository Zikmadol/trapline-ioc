# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7412 attackers** · **6,323,654 hostile actions** · covering 86 day(s) through 2026-12-07

| signal | count |
|---|---|
| GPU / AI-hardware probing | 384 |
| Used a planted canary credential | 357 |
| Seen on more than one sensor | 603 |
| Stage-2 hosts named in payloads | 83 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13938 |
| `ssh-bruteforce` | 2190 |
| `ssh-exploit` | 1516 |
| `redis-exploit` | 1470 |
| `mcp-abuse` | 411 |
| `llamacpp-abuse` | 355 |
| `litellm-key-replay` | 324 |
| `docker-abuse` | 266 |
| `ollama-abuse` | 197 |
| `jupyter-abuse` | 69 |
| `vllm-abuse` | 46 |
| `litellm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3903 |
| `redis` | 1509 |
| `mcp` | 928 |
| `llamacpp` | 852 |
| `litellm` | 605 |
| `vllm` | 593 |
| `docker` | 449 |
| `jupyter` | 424 |
| `ollama` | 363 |
| `hfhub` | 328 |
| `php` | 244 |
| `ray` | 92 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2151 |
| `345gs5662d34` | 1109 |
| `admin` | 1018 |
| `ubuntu` | 446 |
| `guest` | 264 |
| `ftpuser` | 264 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 173 |
| `config` | 158 |
| `george` | 140 |
| `bin` | 139 |
| `1234` | 137 |
| `deploy` | 136 |
| `anton` | 136 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1120 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 677 |
| `1234` | 574 |
| `admin` | 465 |
| `12345678` | 442 |
| `12345` | 392 |
| `1` | 317 |
| `admin123` | 287 |
| `P@ssw0rd` | 278 |
| `password` | 183 |
| `1111` | 177 |
| `123456789` | 165 |
| `admin@123` | 162 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1677 |
| `cd` | 1440 |
| `cat` | 1432 |
| `echo` | 1417 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1079 |
| `PING` | 887 |
| `canary_env` | 789 |


_Generated from first-party honeypot capture. CC BY 4.0._
