# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7167 attackers** · **1,481,944 hostile actions** · covering 82 day(s) through 2026-12-03

| signal | count |
|---|---|
| GPU / AI-hardware probing | 379 |
| Used a planted canary credential | 329 |
| Seen on more than one sensor | 580 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13728 |
| `ssh-bruteforce` | 2163 |
| `ssh-exploit` | 1511 |
| `redis-exploit` | 1413 |
| `mcp-abuse` | 401 |
| `llamacpp-abuse` | 305 |
| `litellm-key-replay` | 285 |
| `docker-abuse` | 259 |
| `ollama-abuse` | 190 |
| `jupyter-abuse` | 65 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3858 |
| `redis` | 1449 |
| `mcp` | 859 |
| `llamacpp` | 760 |
| `vllm` | 554 |
| `litellm` | 533 |
| `docker` | 435 |
| `jupyter` | 378 |
| `ollama` | 347 |
| `hfhub` | 297 |
| `php` | 235 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2137 |
| `345gs5662d34` | 1109 |
| `admin` | 1003 |
| `ubuntu` | 445 |
| `guest` | 257 |
| `ftpuser` | 256 |
| `user` | 231 |
| `test` | 180 |
| `ftp` | 166 |
| `config` | 151 |
| `deploy` | 135 |
| `george` | 134 |
| `bin` | 133 |
| `1234` | 130 |
| `anton` | 130 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1106 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 566 |
| `admin` | 451 |
| `12345678` | 433 |
| `12345` | 380 |
| `1` | 313 |
| `admin123` | 280 |
| `P@ssw0rd` | 270 |
| `password` | 180 |
| `1111` | 170 |
| `123456789` | 161 |
| `admin@123` | 157 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1667 |
| `cd` | 1438 |
| `cat` | 1429 |
| `echo` | 1413 |
| `crontab` | 1357 |
| `lscpu` | 1349 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1045 |
| `PING` | 857 |
| `canary_env` | 720 |


_Generated from first-party honeypot capture. CC BY 4.0._
