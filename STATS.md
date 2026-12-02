# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7089 attackers** · **1,472,240 hostile actions** · covering 81 day(s) through 2026-12-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 374 |
| Used a planted canary credential | 326 |
| Seen on more than one sensor | 566 |
| Stage-2 hosts named in payloads | 79 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13714 |
| `ssh-bruteforce` | 2153 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1392 |
| `mcp-abuse` | 397 |
| `llamacpp-abuse` | 289 |
| `litellm-key-replay` | 278 |
| `docker-abuse` | 255 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 65 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 39 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3842 |
| `redis` | 1429 |
| `mcp` | 828 |
| `llamacpp` | 731 |
| `vllm` | 546 |
| `litellm` | 522 |
| `docker` | 427 |
| `jupyter` | 373 |
| `ollama` | 336 |
| `hfhub` | 291 |
| `php` | 232 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2130 |
| `345gs5662d34` | 1109 |
| `admin` | 997 |
| `ubuntu` | 443 |
| `guest` | 255 |
| `ftpuser` | 253 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 163 |
| `config` | 149 |
| `deploy` | 134 |
| `george` | 132 |
| `bin` | 131 |
| `git` | 128 |
| `1234` | 128 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `123456` | 1100 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 564 |
| `admin` | 446 |
| `12345678` | 431 |
| `12345` | 378 |
| `1` | 310 |
| `admin123` | 277 |
| `P@ssw0rd` | 267 |
| `password` | 180 |
| `1111` | 168 |
| `123456789` | 161 |
| `admin@123` | 155 |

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
| `INFO` | 1034 |
| `PING` | 846 |
| `canary_env` | 699 |


_Generated from first-party honeypot capture. CC BY 4.0._
