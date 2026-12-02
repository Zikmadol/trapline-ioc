# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7081 attackers** · **1,471,876 hostile actions** · covering 81 day(s) through 2026-12-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 374 |
| Used a planted canary credential | 325 |
| Seen on more than one sensor | 566 |
| Stage-2 hosts named in payloads | 79 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13713 |
| `ssh-bruteforce` | 2152 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1391 |
| `mcp-abuse` | 397 |
| `llamacpp-abuse` | 287 |
| `litellm-key-replay` | 275 |
| `docker-abuse` | 255 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 65 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 39 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3841 |
| `redis` | 1427 |
| `mcp` | 825 |
| `llamacpp` | 727 |
| `vllm` | 545 |
| `litellm` | 517 |
| `docker` | 426 |
| `jupyter` | 372 |
| `ollama` | 336 |
| `hfhub` | 291 |
| `php` | 232 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2129 |
| `345gs5662d34` | 1109 |
| `admin` | 996 |
| `ubuntu` | 443 |
| `guest` | 254 |
| `ftpuser` | 251 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 162 |
| `config` | 148 |
| `deploy` | 134 |
| `george` | 131 |
| `bin` | 130 |
| `git` | 128 |
| `1234` | 127 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `123456` | 1099 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 563 |
| `admin` | 445 |
| `12345678` | 430 |
| `12345` | 377 |
| `1` | 310 |
| `admin123` | 276 |
| `P@ssw0rd` | 266 |
| `password` | 180 |
| `1111` | 167 |
| `123456789` | 161 |
| `admin@123` | 154 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1662 |
| `cd` | 1437 |
| `cat` | 1427 |
| `echo` | 1411 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1033 |
| `PING` | 846 |
| `canary_env` | 697 |


_Generated from first-party honeypot capture. CC BY 4.0._
