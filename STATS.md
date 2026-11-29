# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6800 attackers** · **1,435,510 hostile actions** · covering 78 day(s) through 2026-11-29

| signal | count |
|---|---|
| GPU / AI-hardware probing | 358 |
| Used a planted canary credential | 289 |
| Seen on more than one sensor | 547 |
| Stage-2 hosts named in payloads | 74 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13635 |
| `ssh-bruteforce` | 2122 |
| `ssh-exploit` | 1503 |
| `redis-exploit` | 1298 |
| `mcp-abuse` | 379 |
| `litellm-key-replay` | 253 |
| `llamacpp-abuse` | 244 |
| `docker-abuse` | 239 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3798 |
| `redis` | 1331 |
| `mcp` | 756 |
| `llamacpp` | 668 |
| `vllm` | 522 |
| `litellm` | 491 |
| `docker` | 408 |
| `jupyter` | 356 |
| `ollama` | 326 |
| `hfhub` | 282 |
| `php` | 221 |
| `ray` | 83 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2107 |
| `345gs5662d34` | 1109 |
| `admin` | 981 |
| `ubuntu` | 441 |
| `guest` | 250 |
| `ftpuser` | 244 |
| `user` | 230 |
| `test` | 178 |
| `ftp` | 158 |
| `config` | 144 |
| `deploy` | 133 |
| `git` | 128 |
| `george` | 127 |
| `bin` | 126 |
| `1234` | 123 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1085 |
| `123` | 662 |
| `1234` | 553 |
| `admin` | 433 |
| `12345678` | 424 |
| `12345` | 370 |
| `1` | 304 |
| `admin123` | 271 |
| `P@ssw0rd` | 261 |
| `password` | 177 |
| `1111` | 162 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1659 |
| `cd` | 1431 |
| `cat` | 1426 |
| `echo` | 1406 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 948 |
| `PING` | 768 |
| `canary_env` | 633 |


_Generated from first-party honeypot capture. CC BY 4.0._
