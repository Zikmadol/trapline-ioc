# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6813 attackers** · **1,439,438 hostile actions** · covering 79 day(s) through 2026-11-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 360 |
| Used a planted canary credential | 289 |
| Seen on more than one sensor | 548 |
| Stage-2 hosts named in payloads | 74 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13637 |
| `ssh-bruteforce` | 2125 |
| `ssh-exploit` | 1503 |
| `redis-exploit` | 1302 |
| `mcp-abuse` | 380 |
| `litellm-key-replay` | 254 |
| `llamacpp-abuse` | 246 |
| `docker-abuse` | 241 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3801 |
| `redis` | 1335 |
| `mcp` | 761 |
| `llamacpp` | 671 |
| `vllm` | 523 |
| `litellm` | 492 |
| `docker` | 410 |
| `jupyter` | 356 |
| `ollama` | 326 |
| `hfhub` | 283 |
| `php` | 222 |
| `ray` | 83 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2110 |
| `345gs5662d34` | 1109 |
| `admin` | 981 |
| `ubuntu` | 441 |
| `guest` | 250 |
| `ftpuser` | 245 |
| `user` | 229 |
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
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1087 |
| `123` | 663 |
| `1234` | 553 |
| `admin` | 433 |
| `12345678` | 424 |
| `12345` | 370 |
| `1` | 304 |
| `admin123` | 270 |
| `P@ssw0rd` | 261 |
| `password` | 178 |
| `1111` | 162 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1659 |
| `cd` | 1432 |
| `cat` | 1426 |
| `echo` | 1407 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 952 |
| `PING` | 771 |
| `canary_env` | 637 |


_Generated from first-party honeypot capture. CC BY 4.0._
