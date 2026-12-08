# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7513 attackers** · **6,382,202 hostile actions** · covering 87 day(s) through 2026-12-08

| signal | count |
|---|---|
| GPU / AI-hardware probing | 389 |
| Used a planted canary credential | 364 |
| Seen on more than one sensor | 618 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14054 |
| `ssh-bruteforce` | 2203 |
| `ssh-exploit` | 1520 |
| `redis-exploit` | 1492 |
| `mcp-abuse` | 415 |
| `llamacpp-abuse` | 365 |
| `litellm-key-replay` | 330 |
| `docker-abuse` | 282 |
| `ollama-abuse` | 204 |
| `jupyter-abuse` | 69 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3924 |
| `redis` | 1532 |
| `mcp` | 941 |
| `llamacpp` | 871 |
| `litellm` | 619 |
| `vllm` | 603 |
| `docker` | 470 |
| `jupyter` | 432 |
| `ollama` | 374 |
| `hfhub` | 333 |
| `php` | 254 |
| `ray` | 95 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2158 |
| `345gs5662d34` | 1109 |
| `admin` | 1027 |
| `ubuntu` | 449 |
| `guest` | 268 |
| `ftpuser` | 267 |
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
| `123456` | 1127 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 679 |
| `1234` | 578 |
| `admin` | 473 |
| `12345678` | 445 |
| `12345` | 395 |
| `1` | 317 |
| `admin123` | 293 |
| `P@ssw0rd` | 283 |
| `password` | 183 |
| `1111` | 180 |
| `admin@123` | 167 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1683 |
| `cd` | 1442 |
| `cat` | 1435 |
| `echo` | 1419 |
| `crontab` | 1361 |
| `lscpu` | 1353 |
| `ls` | 1239 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1095 |
| `PING` | 900 |
| `canary_env` | 804 |


_Generated from first-party honeypot capture. CC BY 4.0._
