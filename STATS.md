# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6961 attackers** · **1,466,239 hostile actions** · covering 80 day(s) through 2026-12-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 369 |
| Used a planted canary credential | 299 |
| Seen on more than one sensor | 556 |
| Stage-2 hosts named in payloads | 78 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13679 |
| `ssh-bruteforce` | 2143 |
| `ssh-exploit` | 1506 |
| `redis-exploit` | 1351 |
| `mcp-abuse` | 393 |
| `llamacpp-abuse` | 270 |
| `litellm-key-replay` | 267 |
| `docker-abuse` | 250 |
| `ollama-abuse` | 181 |
| `jupyter-abuse` | 62 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 36 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3827 |
| `redis` | 1386 |
| `mcp` | 798 |
| `llamacpp` | 700 |
| `vllm` | 531 |
| `litellm` | 505 |
| `docker` | 420 |
| `jupyter` | 362 |
| `ollama` | 330 |
| `hfhub` | 285 |
| `php` | 226 |
| `ray` | 87 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2127 |
| `345gs5662d34` | 1109 |
| `admin` | 989 |
| `ubuntu` | 443 |
| `guest` | 253 |
| `ftpuser` | 248 |
| `user` | 229 |
| `test` | 179 |
| `ftp` | 160 |
| `config` | 146 |
| `deploy` | 133 |
| `george` | 129 |
| `git` | 128 |
| `bin` | 128 |
| `1234` | 125 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123456` | 1094 |
| `123` | 671 |
| `1234` | 560 |
| `admin` | 439 |
| `12345678` | 427 |
| `12345` | 374 |
| `1` | 307 |
| `admin123` | 274 |
| `P@ssw0rd` | 263 |
| `password` | 179 |
| `1111` | 164 |
| `123456789` | 159 |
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
| `INFO` | 1000 |
| `PING` | 812 |
| `canary_env` | 673 |


_Generated from first-party honeypot capture. CC BY 4.0._
