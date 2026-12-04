# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7227 attackers** · **3,131,090 hostile actions** · covering 83 day(s) through 2026-12-04

| signal | count |
|---|---|
| GPU / AI-hardware probing | 380 |
| Used a planted canary credential | 338 |
| Seen on more than one sensor | 584 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13764 |
| `ssh-bruteforce` | 2169 |
| `ssh-exploit` | 1512 |
| `redis-exploit` | 1429 |
| `mcp-abuse` | 404 |
| `llamacpp-abuse` | 317 |
| `litellm-key-replay` | 296 |
| `docker-abuse` | 261 |
| `ollama-abuse` | 192 |
| `jupyter-abuse` | 64 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3868 |
| `redis` | 1465 |
| `mcp` | 874 |
| `llamacpp` | 774 |
| `vllm` | 557 |
| `litellm` | 546 |
| `docker` | 439 |
| `jupyter` | 384 |
| `ollama` | 353 |
| `hfhub` | 298 |
| `php` | 239 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2141 |
| `345gs5662d34` | 1109 |
| `admin` | 1007 |
| `ubuntu` | 445 |
| `guest` | 259 |
| `ftpuser` | 258 |
| `user` | 231 |
| `test` | 181 |
| `ftp` | 168 |
| `config` | 153 |
| `deploy` | 136 |
| `george` | 136 |
| `bin` | 135 |
| `1234` | 132 |
| `anton` | 132 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1108 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 673 |
| `1234` | 570 |
| `admin` | 455 |
| `12345678` | 435 |
| `12345` | 382 |
| `1` | 314 |
| `admin123` | 282 |
| `P@ssw0rd` | 271 |
| `password` | 181 |
| `1111` | 172 |
| `123456789` | 161 |
| `admin@123` | 159 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1668 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1414 |
| `crontab` | 1358 |
| `lscpu` | 1350 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1054 |
| `PING` | 866 |
| `canary_env` | 733 |


_Generated from first-party honeypot capture. CC BY 4.0._
