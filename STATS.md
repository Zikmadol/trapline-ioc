# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6931 attackers** · **1,453,871 hostile actions** · covering 79 day(s) through 2026-11-30

| signal | count |
|---|---|
| GPU / AI-hardware probing | 367 |
| Used a planted canary credential | 296 |
| Seen on more than one sensor | 555 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13662 |
| `ssh-bruteforce` | 2141 |
| `ssh-exploit` | 1505 |
| `redis-exploit` | 1342 |
| `mcp-abuse` | 391 |
| `llamacpp-abuse` | 264 |
| `litellm-key-replay` | 263 |
| `docker-abuse` | 248 |
| `ollama-abuse` | 181 |
| `jupyter-abuse` | 62 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3823 |
| `redis` | 1377 |
| `mcp` | 790 |
| `llamacpp` | 692 |
| `vllm` | 529 |
| `litellm` | 501 |
| `docker` | 418 |
| `jupyter` | 361 |
| `ollama` | 330 |
| `hfhub` | 285 |
| `php` | 225 |
| `ray` | 87 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2128 |
| `345gs5662d34` | 1109 |
| `admin` | 986 |
| `ubuntu` | 443 |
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
| `123456` | 1091 |
| `123` | 670 |
| `1234` | 556 |
| `admin` | 437 |
| `12345678` | 425 |
| `12345` | 372 |
| `1` | 305 |
| `admin123` | 273 |
| `P@ssw0rd` | 262 |
| `password` | 178 |
| `1111` | 163 |
| `123456789` | 157 |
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
| `INFO` | 992 |
| `PING` | 804 |
| `canary_env` | 665 |


_Generated from first-party honeypot capture. CC BY 4.0._
