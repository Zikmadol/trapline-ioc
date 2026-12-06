# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7380 attackers** · **6,306,484 hostile actions** · covering 85 day(s) through 2026-12-06

| signal | count |
|---|---|
| GPU / AI-hardware probing | 384 |
| Used a planted canary credential | 351 |
| Seen on more than one sensor | 602 |
| Stage-2 hosts named in payloads | 83 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13916 |
| `ssh-bruteforce` | 2184 |
| `ssh-exploit` | 1515 |
| `redis-exploit` | 1464 |
| `mcp-abuse` | 410 |
| `llamacpp-abuse` | 346 |
| `litellm-key-replay` | 319 |
| `docker-abuse` | 267 |
| `ollama-abuse` | 196 |
| `jupyter-abuse` | 70 |
| `litellm-abuse` | 47 |
| `vllm-abuse` | 45 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3895 |
| `redis` | 1503 |
| `mcp` | 923 |
| `llamacpp` | 840 |
| `litellm` | 598 |
| `vllm` | 590 |
| `docker` | 449 |
| `jupyter` | 422 |
| `ollama` | 361 |
| `hfhub` | 326 |
| `php` | 241 |
| `ray` | 92 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2147 |
| `345gs5662d34` | 1109 |
| `admin` | 1016 |
| `ubuntu` | 445 |
| `guest` | 263 |
| `ftpuser` | 263 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 172 |
| `config` | 157 |
| `george` | 139 |
| `bin` | 138 |
| `deploy` | 136 |
| `1234` | 136 |
| `anton` | 135 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1118 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 676 |
| `1234` | 573 |
| `admin` | 464 |
| `12345678` | 441 |
| `12345` | 390 |
| `1` | 317 |
| `admin123` | 285 |
| `P@ssw0rd` | 277 |
| `password` | 183 |
| `1111` | 176 |
| `123456789` | 164 |
| `admin@123` | 161 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1674 |
| `cd` | 1439 |
| `cat` | 1431 |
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
| `canary_env` | 780 |


_Generated from first-party honeypot capture. CC BY 4.0._
