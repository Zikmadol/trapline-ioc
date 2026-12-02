# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7095 attackers** · **1,472,976 hostile actions** · covering 81 day(s) through 2026-12-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 375 |
| Used a planted canary credential | 326 |
| Seen on more than one sensor | 568 |
| Stage-2 hosts named in payloads | 79 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13714 |
| `ssh-bruteforce` | 2154 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1395 |
| `mcp-abuse` | 397 |
| `llamacpp-abuse` | 291 |
| `litellm-key-replay` | 279 |
| `docker-abuse` | 255 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 65 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 39 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3843 |
| `redis` | 1431 |
| `mcp` | 831 |
| `llamacpp` | 734 |
| `vllm` | 548 |
| `litellm` | 523 |
| `docker` | 427 |
| `jupyter` | 373 |
| `ollama` | 336 |
| `hfhub` | 292 |
| `php` | 233 |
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
| `ftp` | 164 |
| `config` | 149 |
| `deploy` | 134 |
| `george` | 132 |
| `bin` | 131 |
| `git` | 129 |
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
| `INFO` | 1035 |
| `PING` | 848 |
| `canary_env` | 701 |


_Generated from first-party honeypot capture. CC BY 4.0._
