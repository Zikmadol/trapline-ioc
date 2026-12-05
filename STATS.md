# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7310 attackers** · **6,273,715 hostile actions** · covering 84 day(s) through 2026-12-05

| signal | count |
|---|---|
| GPU / AI-hardware probing | 381 |
| Used a planted canary credential | 350 |
| Seen on more than one sensor | 594 |
| Stage-2 hosts named in payloads | 81 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13837 |
| `ssh-bruteforce` | 2178 |
| `ssh-exploit` | 1514 |
| `redis-exploit` | 1441 |
| `mcp-abuse` | 408 |
| `llamacpp-abuse` | 336 |
| `litellm-key-replay` | 308 |
| `docker-abuse` | 265 |
| `ollama-abuse` | 194 |
| `jupyter-abuse` | 66 |
| `litellm-abuse` | 45 |
| `vllm-abuse` | 41 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3885 |
| `redis` | 1478 |
| `mcp` | 907 |
| `llamacpp` | 813 |
| `litellm` | 581 |
| `vllm` | 576 |
| `docker` | 446 |
| `jupyter` | 404 |
| `ollama` | 358 |
| `hfhub` | 315 |
| `php` | 240 |
| `ray` | 91 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2146 |
| `345gs5662d34` | 1109 |
| `admin` | 1013 |
| `ubuntu` | 444 |
| `guest` | 261 |
| `ftpuser` | 261 |
| `user` | 233 |
| `test` | 181 |
| `ftp` | 171 |
| `config` | 155 |
| `george` | 138 |
| `bin` | 137 |
| `deploy` | 136 |
| `1234` | 135 |
| `anton` | 134 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1113 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 675 |
| `1234` | 571 |
| `admin` | 461 |
| `12345678` | 438 |
| `12345` | 388 |
| `1` | 315 |
| `admin123` | 286 |
| `P@ssw0rd` | 275 |
| `password` | 183 |
| `1111` | 175 |
| `123456789` | 164 |
| `admin@123` | 162 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1673 |
| `cd` | 1439 |
| `cat` | 1431 |
| `echo` | 1416 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1060 |
| `PING` | 872 |
| `canary_env` | 762 |


_Generated from first-party honeypot capture. CC BY 4.0._
