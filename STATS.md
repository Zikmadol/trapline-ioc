# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6614 attackers** · **1,411,760 hostile actions** · covering 77 day(s) through 2026-11-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 353 |
| Used a planted canary credential | 280 |
| Seen on more than one sensor | 534 |
| Stage-2 hosts named in payloads | 75 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13617 |
| `ssh-bruteforce` | 2049 |
| `ssh-exploit` | 1499 |
| `redis-exploit` | 1243 |
| `mcp-abuse` | 367 |
| `litellm-key-replay` | 242 |
| `docker-abuse` | 237 |
| `llamacpp-abuse` | 230 |
| `ollama-abuse` | 173 |
| `jupyter-abuse` | 59 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 35 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3718 |
| `redis` | 1276 |
| `mcp` | 726 |
| `llamacpp` | 644 |
| `vllm` | 511 |
| `litellm` | 475 |
| `docker` | 399 |
| `jupyter` | 346 |
| `ollama` | 318 |
| `hfhub` | 276 |
| `php` | 214 |
| `ray` | 80 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2041 |
| `345gs5662d34` | 1109 |
| `admin` | 972 |
| `ubuntu` | 437 |
| `guest` | 247 |
| `ftpuser` | 241 |
| `user` | 226 |
| `test` | 177 |
| `ftp` | 155 |
| `config` | 140 |
| `deploy` | 132 |
| `git` | 128 |
| `bin` | 123 |
| `george` | 123 |
| `administrator` | 121 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1104 |
| `3245gs5662d34` | 1097 |
| `123456` | 1067 |
| `123` | 652 |
| `1234` | 548 |
| `admin` | 427 |
| `12345678` | 418 |
| `12345` | 364 |
| `1` | 303 |
| `admin123` | 268 |
| `P@ssw0rd` | 259 |
| `password` | 178 |
| `1111` | 158 |
| `123456789` | 154 |
| `000000` | 150 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1651 |
| `cat` | 1419 |
| `cd` | 1411 |
| `echo` | 1385 |
| `crontab` | 1352 |
| `lscpu` | 1344 |
| `ls` | 1233 |
| `free` | 1227 |
| `whoami` | 1225 |
| `df` | 1223 |
| `w` | 1222 |
| `top` | 1221 |
| `INFO` | 897 |
| `PING` | 719 |
| `canary_env` | 606 |


_Generated from first-party honeypot capture. CC BY 4.0._
