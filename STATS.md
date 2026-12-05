# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7294 attackers** · **6,266,422 hostile actions** · covering 84 day(s) through 2026-12-05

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
| `ssh-bruteforce` | 2175 |
| `ssh-exploit` | 1514 |
| `redis-exploit` | 1437 |
| `mcp-abuse` | 407 |
| `llamacpp-abuse` | 331 |
| `litellm-key-replay` | 307 |
| `docker-abuse` | 265 |
| `ollama-abuse` | 194 |
| `jupyter-abuse` | 66 |
| `vllm-abuse` | 43 |
| `litellm-abuse` | 43 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3880 |
| `redis` | 1474 |
| `mcp` | 902 |
| `llamacpp` | 807 |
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
| `admin` | 1012 |
| `ubuntu` | 444 |
| `guest` | 260 |
| `ftpuser` | 260 |
| `user` | 233 |
| `test` | 181 |
| `ftp` | 170 |
| `config` | 154 |
| `george` | 137 |
| `deploy` | 136 |
| `bin` | 136 |
| `1234` | 134 |
| `anton` | 133 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1111 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 675 |
| `1234` | 570 |
| `admin` | 460 |
| `12345678` | 437 |
| `12345` | 387 |
| `1` | 316 |
| `admin123` | 285 |
| `P@ssw0rd` | 274 |
| `password` | 183 |
| `1111` | 175 |
| `123456789` | 163 |
| `admin@123` | 160 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1671 |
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
| `INFO` | 1059 |
| `PING` | 871 |
| `canary_env` | 757 |


_Generated from first-party honeypot capture. CC BY 4.0._
