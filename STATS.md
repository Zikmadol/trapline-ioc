# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7058 attackers** · **1,469,233 hostile actions** · covering 81 day(s) through 2026-12-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 372 |
| Used a planted canary credential | 325 |
| Seen on more than one sensor | 563 |
| Stage-2 hosts named in payloads | 79 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13713 |
| `ssh-bruteforce` | 2149 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1384 |
| `mcp-abuse` | 395 |
| `llamacpp-abuse` | 283 |
| `litellm-key-replay` | 271 |
| `docker-abuse` | 254 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 64 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 38 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3837 |
| `redis` | 1420 |
| `mcp` | 817 |
| `llamacpp` | 719 |
| `vllm` | 542 |
| `litellm` | 511 |
| `docker` | 425 |
| `jupyter` | 369 |
| `ollama` | 335 |
| `hfhub` | 287 |
| `php` | 230 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2129 |
| `345gs5662d34` | 1109 |
| `admin` | 993 |
| `ubuntu` | 443 |
| `guest` | 254 |
| `ftpuser` | 249 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 161 |
| `config` | 147 |
| `deploy` | 134 |
| `george` | 130 |
| `bin` | 129 |
| `git` | 128 |
| `1234` | 126 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `123456` | 1097 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 562 |
| `admin` | 442 |
| `12345678` | 429 |
| `12345` | 375 |
| `1` | 310 |
| `admin123` | 275 |
| `P@ssw0rd` | 264 |
| `password` | 179 |
| `1111` | 166 |
| `123456789` | 161 |
| `admin@123` | 153 |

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
| `INFO` | 1028 |
| `PING` | 840 |
| `canary_env` | 691 |


_Generated from first-party honeypot capture. CC BY 4.0._
