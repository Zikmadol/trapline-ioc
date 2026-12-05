# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7292 attackers** · **6,262,439 hostile actions** · covering 84 day(s) through 2026-12-05

| signal | count |
|---|---|
| GPU / AI-hardware probing | 381 |
| Used a planted canary credential | 348 |
| Seen on more than one sensor | 592 |
| Stage-2 hosts named in payloads | 81 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13829 |
| `ssh-bruteforce` | 2176 |
| `ssh-exploit` | 1513 |
| `redis-exploit` | 1436 |
| `mcp-abuse` | 407 |
| `llamacpp-abuse` | 330 |
| `litellm-key-replay` | 307 |
| `docker-abuse` | 265 |
| `ollama-abuse` | 194 |
| `jupyter-abuse` | 66 |
| `litellm-abuse` | 44 |
| `vllm-abuse` | 42 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3880 |
| `redis` | 1473 |
| `mcp` | 902 |
| `llamacpp` | 806 |
| `litellm` | 577 |
| `vllm` | 573 |
| `docker` | 445 |
| `jupyter` | 401 |
| `ollama` | 357 |
| `hfhub` | 313 |
| `php` | 240 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2144 |
| `345gs5662d34` | 1109 |
| `admin` | 1011 |
| `ubuntu` | 444 |
| `guest` | 260 |
| `ftpuser` | 260 |
| `user` | 233 |
| `test` | 181 |
| `ftp` | 170 |
| `config` | 154 |
| `deploy` | 137 |
| `george` | 137 |
| `bin` | 136 |
| `1234` | 134 |
| `anton` | 133 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1112 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 676 |
| `1234` | 571 |
| `admin` | 460 |
| `12345678` | 438 |
| `12345` | 387 |
| `1` | 316 |
| `admin123` | 284 |
| `P@ssw0rd` | 274 |
| `password` | 183 |
| `1111` | 174 |
| `123456789` | 163 |
| `admin@123` | 160 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1670 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1416 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1058 |
| `PING` | 871 |
| `canary_env` | 756 |


_Generated from first-party honeypot capture. CC BY 4.0._
