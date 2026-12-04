# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7221 attackers** · **2,561,294 hostile actions** · covering 83 day(s) through 2026-12-04

| signal | count |
|---|---|
| GPU / AI-hardware probing | 379 |
| Used a planted canary credential | 336 |
| Seen on more than one sensor | 584 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13748 |
| `ssh-bruteforce` | 2168 |
| `ssh-exploit` | 1511 |
| `redis-exploit` | 1429 |
| `mcp-abuse` | 403 |
| `llamacpp-abuse` | 317 |
| `litellm-key-replay` | 296 |
| `docker-abuse` | 260 |
| `ollama-abuse` | 192 |
| `jupyter-abuse` | 64 |
| `vllm-abuse` | 40 |
| `litellm-abuse` | 40 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3866 |
| `redis` | 1465 |
| `mcp` | 873 |
| `llamacpp` | 774 |
| `vllm` | 557 |
| `litellm` | 546 |
| `docker` | 437 |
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
| `admin` | 1005 |
| `ubuntu` | 445 |
| `guest` | 258 |
| `ftpuser` | 257 |
| `user` | 231 |
| `test` | 181 |
| `ftp` | 167 |
| `config` | 152 |
| `deploy` | 136 |
| `george` | 135 |
| `bin` | 134 |
| `1234` | 131 |
| `anton` | 131 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1108 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 568 |
| `admin` | 454 |
| `12345678` | 434 |
| `12345` | 381 |
| `1` | 313 |
| `admin123` | 281 |
| `P@ssw0rd` | 270 |
| `password` | 181 |
| `1111` | 171 |
| `123456789` | 161 |
| `admin@123` | 158 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1667 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1413 |
| `crontab` | 1357 |
| `lscpu` | 1349 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1054 |
| `PING` | 866 |
| `canary_env` | 732 |


_Generated from first-party honeypot capture. CC BY 4.0._
