# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6900 attackers** · **1,452,787 hostile actions** · covering 79 day(s) through 2026-11-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 365 |
| Used a planted canary credential | 295 |
| Seen on more than one sensor | 554 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13653 |
| `ssh-bruteforce` | 2140 |
| `ssh-exploit` | 1504 |
| `redis-exploit` | 1327 |
| `mcp-abuse` | 386 |
| `llamacpp-abuse` | 263 |
| `litellm-key-replay` | 259 |
| `docker-abuse` | 247 |
| `ollama-abuse` | 180 |
| `jupyter-abuse` | 61 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3820 |
| `redis` | 1361 |
| `mcp` | 782 |
| `llamacpp` | 690 |
| `vllm` | 526 |
| `litellm` | 497 |
| `docker` | 417 |
| `jupyter` | 359 |
| `ollama` | 328 |
| `hfhub` | 284 |
| `php` | 225 |
| `ray` | 84 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2126 |
| `345gs5662d34` | 1109 |
| `admin` | 985 |
| `ubuntu` | 442 |
| `guest` | 252 |
| `ftpuser` | 246 |
| `user` | 229 |
| `test` | 179 |
| `ftp` | 159 |
| `config` | 145 |
| `deploy` | 133 |
| `git` | 128 |
| `george` | 128 |
| `bin` | 127 |
| `1234` | 124 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1090 |
| `123` | 669 |
| `1234` | 555 |
| `admin` | 437 |
| `12345678` | 425 |
| `12345` | 371 |
| `1` | 305 |
| `admin123` | 273 |
| `P@ssw0rd` | 262 |
| `password` | 178 |
| `1111` | 163 |
| `123456789` | 156 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1661 |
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
| `INFO` | 977 |
| `PING` | 792 |
| `canary_env` | 659 |


_Generated from first-party honeypot capture. CC BY 4.0._
