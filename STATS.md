# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7720 attackers** · **6,585,004 hostile actions** · covering 91 day(s) through 2026-12-12

| signal | count |
|---|---|
| GPU / AI-hardware probing | 408 |
| Used a planted canary credential | 437 |
| Seen on more than one sensor | 516 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14390 |
| `ssh-bruteforce` | 2372 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 1356 |
| `mcp-abuse` | 428 |
| `llamacpp-abuse` | 385 |
| `litellm-key-replay` | 339 |
| `docker-abuse` | 300 |
| `ollama-abuse` | 214 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4056 |
| `redis` | 1401 |
| `mcp` | 944 |
| `llamacpp` | 865 |
| `litellm` | 632 |
| `vllm` | 574 |
| `docker` | 461 |
| `jupyter` | 402 |
| `ollama` | 371 |
| `hfhub` | 290 |
| `php` | 189 |
| `ray` | 116 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2197 |
| `345gs5662d34` | 1109 |
| `admin` | 1051 |
| `ubuntu` | 462 |
| `guest` | 279 |
| `ftpuser` | 275 |
| `user` | 233 |
| `ftp` | 186 |
| `test` | 180 |
| `config` | 170 |
| `george` | 152 |
| `bin` | 151 |
| `1234` | 149 |
| `anton` | 148 |
| `installer` | 148 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1153 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 699 |
| `1234` | 588 |
| `admin` | 491 |
| `12345678` | 454 |
| `12345` | 407 |
| `1` | 317 |
| `admin123` | 303 |
| `P@ssw0rd` | 292 |
| `1111` | 189 |
| `password` | 185 |
| `admin@123` | 175 |
| `abcd1234` | 171 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1697 |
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
| `INFO` | 952 |
| `canary_env` | 843 |
| `PING` | 814 |


_Generated from first-party honeypot capture. CC BY 4.0._
