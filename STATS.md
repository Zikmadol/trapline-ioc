# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6627 attackers** · **1,412,328 hostile actions** · covering 77 day(s) through 2026-11-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 354 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 535 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13617 |
| `ssh-bruteforce` | 2053 |
| `ssh-exploit` | 1501 |
| `redis-exploit` | 1246 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 245 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 230 |
| `ollama-abuse` | 174 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3725 |
| `redis` | 1279 |
| `mcp` | 727 |
| `llamacpp` | 645 |
| `vllm` | 513 |
| `litellm` | 478 |
| `docker` | 400 |
| `jupyter` | 347 |
| `ollama` | 320 |
| `hfhub` | 277 |
| `php` | 215 |
| `ray` | 80 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2047 |
| `345gs5662d34` | 1109 |
| `admin` | 973 |
| `ubuntu` | 437 |
| `guest` | 247 |
| `ftpuser` | 241 |
| `user` | 226 |
| `test` | 177 |
| `ftp` | 155 |
| `config` | 140 |
| `deploy` | 133 |
| `git` | 128 |
| `bin` | 123 |
| `george` | 123 |
| `administrator` | 122 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1068 |
| `123` | 655 |
| `1234` | 549 |
| `admin` | 427 |
| `12345678` | 419 |
| `12345` | 365 |
| `1` | 304 |
| `admin123` | 268 |
| `P@ssw0rd` | 259 |
| `password` | 178 |
| `1111` | 158 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1653 |
| `cat` | 1420 |
| `cd` | 1412 |
| `echo` | 1386 |
| `crontab` | 1353 |
| `lscpu` | 1345 |
| `ls` | 1234 |
| `free` | 1228 |
| `whoami` | 1226 |
| `df` | 1224 |
| `w` | 1223 |
| `top` | 1222 |
| `INFO` | 900 |
| `PING` | 721 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
