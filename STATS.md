# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7389 attackers** · **6,313,361 hostile actions** · covering 85 day(s) through 2026-12-06

| signal | count |
|---|---|
| GPU / AI-hardware probing | 384 |
| Used a planted canary credential | 351 |
| Seen on more than one sensor | 602 |
| Stage-2 hosts named in payloads | 83 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13921 |
| `ssh-bruteforce` | 2188 |
| `ssh-exploit` | 1516 |
| `redis-exploit` | 1464 |
| `mcp-abuse` | 412 |
| `llamacpp-abuse` | 349 |
| `litellm-key-replay` | 321 |
| `docker-abuse` | 267 |
| `ollama-abuse` | 196 |
| `jupyter-abuse` | 69 |
| `vllm-abuse` | 45 |
| `litellm-abuse` | 45 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3900 |
| `redis` | 1503 |
| `mcp` | 924 |
| `llamacpp` | 843 |
| `litellm` | 600 |
| `vllm` | 591 |
| `docker` | 449 |
| `jupyter` | 423 |
| `ollama` | 361 |
| `hfhub` | 327 |
| `php` | 241 |
| `ray` | 92 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2149 |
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
| `12345` | 391 |
| `1` | 317 |
| `admin123` | 287 |
| `P@ssw0rd` | 278 |
| `password` | 183 |
| `1111` | 177 |
| `123456789` | 164 |
| `admin@123` | 162 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1676 |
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
| `INFO` | 1075 |
| `PING` | 882 |
| `canary_env` | 782 |


_Generated from first-party honeypot capture. CC BY 4.0._
