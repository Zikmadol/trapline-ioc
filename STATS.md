# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7520 attackers** · **6,386,439 hostile actions** · covering 87 day(s) through 2026-12-08

| signal | count |
|---|---|
| GPU / AI-hardware probing | 391 |
| Used a planted canary credential | 365 |
| Seen on more than one sensor | 620 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14060 |
| `ssh-bruteforce` | 2203 |
| `ssh-exploit` | 1523 |
| `redis-exploit` | 1494 |
| `mcp-abuse` | 415 |
| `llamacpp-abuse` | 365 |
| `litellm-key-replay` | 331 |
| `docker-abuse` | 282 |
| `ollama-abuse` | 204 |
| `jupyter-abuse` | 69 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3927 |
| `redis` | 1534 |
| `mcp` | 942 |
| `llamacpp` | 872 |
| `litellm` | 622 |
| `vllm` | 606 |
| `docker` | 471 |
| `jupyter` | 433 |
| `ollama` | 374 |
| `hfhub` | 333 |
| `php` | 255 |
| `ray` | 95 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2159 |
| `345gs5662d34` | 1109 |
| `admin` | 1028 |
| `ubuntu` | 449 |
| `guest` | 268 |
| `ftpuser` | 268 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 177 |
| `config` | 162 |
| `george` | 144 |
| `bin` | 143 |
| `1234` | 141 |
| `anton` | 140 |
| `installer` | 140 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1129 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 680 |
| `1234` | 579 |
| `admin` | 473 |
| `12345678` | 446 |
| `12345` | 396 |
| `1` | 318 |
| `admin123` | 293 |
| `P@ssw0rd` | 284 |
| `password` | 183 |
| `1111` | 180 |
| `admin@123` | 167 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1686 |
| `cd` | 1442 |
| `cat` | 1436 |
| `echo` | 1421 |
| `crontab` | 1362 |
| `lscpu` | 1355 |
| `ls` | 1240 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1096 |
| `PING` | 902 |
| `canary_env` | 804 |


_Generated from first-party honeypot capture. CC BY 4.0._
