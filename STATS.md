# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6949 attackers** · **1,455,546 hostile actions** · covering 80 day(s) through 2026-12-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 369 |
| Used a planted canary credential | 299 |
| Seen on more than one sensor | 555 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13679 |
| `ssh-bruteforce` | 2142 |
| `ssh-exploit` | 1506 |
| `redis-exploit` | 1346 |
| `mcp-abuse` | 392 |
| `llamacpp-abuse` | 268 |
| `litellm-key-replay` | 265 |
| `docker-abuse` | 249 |
| `ollama-abuse` | 181 |
| `jupyter-abuse` | 62 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3825 |
| `redis` | 1381 |
| `mcp` | 795 |
| `llamacpp` | 697 |
| `vllm` | 531 |
| `litellm` | 503 |
| `docker` | 419 |
| `jupyter` | 362 |
| `ollama` | 330 |
| `hfhub` | 285 |
| `php` | 225 |
| `ray` | 87 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2129 |
| `345gs5662d34` | 1109 |
| `admin` | 986 |
| `ubuntu` | 444 |
| `guest` | 252 |
| `ftpuser` | 247 |
| `user` | 229 |
| `test` | 179 |
| `ftp` | 159 |
| `config` | 145 |
| `deploy` | 133 |
| `git` | 129 |
| `george` | 128 |
| `bin` | 127 |
| `1234` | 124 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1093 |
| `123` | 670 |
| `1234` | 558 |
| `admin` | 438 |
| `12345678` | 425 |
| `12345` | 372 |
| `1` | 306 |
| `admin123` | 273 |
| `P@ssw0rd` | 263 |
| `password` | 179 |
| `1111` | 163 |
| `123456789` | 158 |
| `000000` | 151 |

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
| `INFO` | 996 |
| `PING` | 808 |
| `canary_env` | 670 |


_Generated from first-party honeypot capture. CC BY 4.0._
