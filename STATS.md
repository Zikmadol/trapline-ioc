# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7442 attackers** · **6,335,526 hostile actions** · covering 86 day(s) through 2026-12-07

| signal | count |
|---|---|
| GPU / AI-hardware probing | 386 |
| Used a planted canary credential | 359 |
| Seen on more than one sensor | 606 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13964 |
| `ssh-bruteforce` | 2195 |
| `ssh-exploit` | 1517 |
| `redis-exploit` | 1479 |
| `mcp-abuse` | 410 |
| `llamacpp-abuse` | 359 |
| `litellm-key-replay` | 326 |
| `docker-abuse` | 267 |
| `ollama-abuse` | 199 |
| `jupyter-abuse` | 68 |
| `vllm-abuse` | 47 |
| `litellm-abuse` | 47 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3909 |
| `redis` | 1518 |
| `mcp` | 932 |
| `llamacpp` | 859 |
| `litellm` | 608 |
| `vllm` | 594 |
| `docker` | 452 |
| `jupyter` | 425 |
| `ollama` | 365 |
| `hfhub` | 328 |
| `php` | 247 |
| `ray` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2154 |
| `345gs5662d34` | 1109 |
| `admin` | 1021 |
| `ubuntu` | 446 |
| `guest` | 265 |
| `ftpuser` | 265 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 174 |
| `config` | 159 |
| `george` | 141 |
| `bin` | 140 |
| `1234` | 138 |
| `anton` | 137 |
| `guest1` | 137 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1123 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 677 |
| `1234` | 576 |
| `admin` | 467 |
| `12345678` | 443 |
| `12345` | 393 |
| `1` | 317 |
| `admin123` | 288 |
| `P@ssw0rd` | 279 |
| `password` | 183 |
| `1111` | 178 |
| `123456789` | 165 |
| `admin@123` | 163 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1680 |
| `cd` | 1440 |
| `cat` | 1433 |
| `echo` | 1418 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1239 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1084 |
| `PING` | 892 |
| `canary_env` | 792 |


_Generated from first-party honeypot capture. CC BY 4.0._
