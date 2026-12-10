# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7551 attackers** · **6,490,230 hostile actions** · covering 89 day(s) through 2026-12-10

| signal | count |
|---|---|
| GPU / AI-hardware probing | 402 |
| Used a planted canary credential | 384 |
| Seen on more than one sensor | 498 |
| Stage-2 hosts named in payloads | 92 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14162 |
| `ssh-bruteforce` | 2351 |
| `ssh-exploit` | 1527 |
| `redis-exploit` | 1333 |
| `mcp-abuse` | 421 |
| `llamacpp-abuse` | 369 |
| `litellm-key-replay` | 334 |
| `docker-abuse` | 291 |
| `ollama-abuse` | 210 |
| `jupyter-abuse` | 72 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4025 |
| `redis` | 1376 |
| `mcp` | 917 |
| `llamacpp` | 831 |
| `litellm` | 621 |
| `vllm` | 564 |
| `docker` | 443 |
| `jupyter` | 390 |
| `ollama` | 360 |
| `hfhub` | 280 |
| `php` | 173 |
| `ray` | 109 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2182 |
| `345gs5662d34` | 1109 |
| `admin` | 1041 |
| `ubuntu` | 460 |
| `guest` | 273 |
| `ftpuser` | 270 |
| `user` | 231 |
| `ftp` | 181 |
| `test` | 180 |
| `config` | 165 |
| `george` | 147 |
| `bin` | 146 |
| `1234` | 144 |
| `anton` | 143 |
| `installer` | 143 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1145 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 695 |
| `1234` | 582 |
| `admin` | 482 |
| `12345678` | 448 |
| `12345` | 400 |
| `1` | 317 |
| `admin123` | 298 |
| `P@ssw0rd` | 286 |
| `password` | 184 |
| `1111` | 183 |
| `admin@123` | 170 |
| `abcd1234` | 166 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1693 |
| `cd` | 1443 |
| `cat` | 1439 |
| `echo` | 1427 |
| `crontab` | 1365 |
| `lscpu` | 1357 |
| `ls` | 1242 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 932 |
| `canary_env` | 817 |
| `PING` | 800 |


_Generated from first-party honeypot capture. CC BY 4.0._
