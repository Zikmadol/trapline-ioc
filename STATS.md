# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7569 attackers** · **6,426,492 hostile actions** · covering 88 day(s) through 2026-12-09

| signal | count |
|---|---|
| GPU / AI-hardware probing | 397 |
| Used a planted canary credential | 372 |
| Seen on more than one sensor | 628 |
| Stage-2 hosts named in payloads | 88 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14112 |
| `ssh-bruteforce` | 2210 |
| `ssh-exploit` | 1525 |
| `redis-exploit` | 1508 |
| `mcp-abuse` | 416 |
| `llamacpp-abuse` | 367 |
| `litellm-key-replay` | 333 |
| `docker-abuse` | 288 |
| `ollama-abuse` | 206 |
| `jupyter-abuse` | 70 |
| `litellm-abuse` | 51 |
| `vllm-abuse` | 47 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3943 |
| `redis` | 1550 |
| `mcp` | 956 |
| `llamacpp` | 884 |
| `litellm` | 631 |
| `vllm` | 617 |
| `docker` | 477 |
| `jupyter` | 440 |
| `ollama` | 379 |
| `hfhub` | 343 |
| `php` | 259 |
| `ray` | 101 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2165 |
| `345gs5662d34` | 1109 |
| `admin` | 1034 |
| `ubuntu` | 450 |
| `guest` | 269 |
| `ftpuser` | 268 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 178 |
| `config` | 163 |
| `george` | 146 |
| `bin` | 144 |
| `1234` | 142 |
| `anton` | 141 |
| `installer` | 141 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1128 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 680 |
| `1234` | 579 |
| `admin` | 475 |
| `12345678` | 446 |
| `12345` | 396 |
| `1` | 317 |
| `admin123` | 295 |
| `P@ssw0rd` | 284 |
| `password` | 183 |
| `1111` | 181 |
| `admin@123` | 168 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1689 |
| `cd` | 1442 |
| `cat` | 1438 |
| `echo` | 1425 |
| `crontab` | 1364 |
| `lscpu` | 1356 |
| `ls` | 1242 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1105 |
| `PING` | 908 |
| `canary_env` | 810 |


_Generated from first-party honeypot capture. CC BY 4.0._
