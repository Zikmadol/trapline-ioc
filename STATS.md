# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6854 attackers** · **1,446,372 hostile actions** · covering 79 day(s) through 2026-11-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 363 |
| Used a planted canary credential | 291 |
| Seen on more than one sensor | 552 |
| Stage-2 hosts named in payloads | 76 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13645 |
| `ssh-bruteforce` | 2135 |
| `ssh-exploit` | 1503 |
| `redis-exploit` | 1312 |
| `mcp-abuse` | 383 |
| `litellm-key-replay` | 257 |
| `llamacpp-abuse` | 253 |
| `docker-abuse` | 244 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 60 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3814 |
| `redis` | 1346 |
| `mcp` | 770 |
| `llamacpp` | 679 |
| `vllm` | 524 |
| `litellm` | 495 |
| `docker` | 413 |
| `jupyter` | 356 |
| `ollama` | 327 |
| `hfhub` | 283 |
| `php` | 223 |
| `ray` | 84 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2122 |
| `345gs5662d34` | 1109 |
| `admin` | 983 |
| `ubuntu` | 441 |
| `guest` | 251 |
| `ftpuser` | 245 |
| `user` | 229 |
| `test` | 179 |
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
| `123456` | 1088 |
| `123` | 666 |
| `1234` | 554 |
| `admin` | 435 |
| `12345678` | 424 |
| `12345` | 370 |
| `1` | 305 |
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
| `cd` | 1435 |
| `cat` | 1426 |
| `echo` | 1410 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 962 |
| `PING` | 780 |
| `canary_env` | 647 |


_Generated from first-party honeypot capture. CC BY 4.0._
