# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7424 attackers** · **6,327,781 hostile actions** · covering 86 day(s) through 2026-12-07

| signal | count |
|---|---|
| GPU / AI-hardware probing | 384 |
| Used a planted canary credential | 359 |
| Seen on more than one sensor | 606 |
| Stage-2 hosts named in payloads | 85 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13949 |
| `ssh-bruteforce` | 2193 |
| `ssh-exploit` | 1516 |
| `redis-exploit` | 1473 |
| `mcp-abuse` | 411 |
| `llamacpp-abuse` | 356 |
| `litellm-key-replay` | 325 |
| `docker-abuse` | 266 |
| `ollama-abuse` | 197 |
| `jupyter-abuse` | 69 |
| `vllm-abuse` | 46 |
| `litellm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3906 |
| `redis` | 1512 |
| `mcp` | 930 |
| `llamacpp` | 854 |
| `litellm` | 606 |
| `vllm` | 594 |
| `docker` | 451 |
| `jupyter` | 425 |
| `ollama` | 363 |
| `hfhub` | 328 |
| `php` | 244 |
| `ray` | 92 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2152 |
| `345gs5662d34` | 1109 |
| `admin` | 1020 |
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
| `123456` | 1121 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 677 |
| `1234` | 575 |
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
| `uname` | 1677 |
| `cd` | 1440 |
| `cat` | 1432 |
| `echo` | 1417 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1082 |
| `PING` | 889 |
| `canary_env` | 790 |


_Generated from first-party honeypot capture. CC BY 4.0._
