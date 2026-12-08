# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7509 attackers** · **6,380,247 hostile actions** · covering 87 day(s) through 2026-12-08

| signal | count |
|---|---|
| GPU / AI-hardware probing | 389 |
| Used a planted canary credential | 364 |
| Seen on more than one sensor | 616 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14049 |
| `ssh-bruteforce` | 2204 |
| `ssh-exploit` | 1519 |
| `redis-exploit` | 1490 |
| `mcp-abuse` | 415 |
| `llamacpp-abuse` | 365 |
| `litellm-key-replay` | 330 |
| `docker-abuse` | 281 |
| `ollama-abuse` | 205 |
| `jupyter-abuse` | 69 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 46 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3923 |
| `redis` | 1530 |
| `mcp` | 940 |
| `llamacpp` | 871 |
| `litellm` | 619 |
| `vllm` | 601 |
| `docker` | 468 |
| `jupyter` | 431 |
| `ollama` | 373 |
| `hfhub` | 333 |
| `php` | 253 |
| `ray` | 94 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2158 |
| `345gs5662d34` | 1109 |
| `admin` | 1027 |
| `ubuntu` | 448 |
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
| `123456` | 1128 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 679 |
| `1234` | 579 |
| `admin` | 473 |
| `12345678` | 445 |
| `12345` | 396 |
| `1` | 317 |
| `admin123` | 292 |
| `P@ssw0rd` | 283 |
| `password` | 183 |
| `1111` | 181 |
| `admin@123` | 167 |
| `123456789` | 164 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1682 |
| `cd` | 1441 |
| `cat` | 1434 |
| `echo` | 1419 |
| `crontab` | 1361 |
| `lscpu` | 1353 |
| `ls` | 1239 |
| `free` | 1232 |
| `whoami` | 1230 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1094 |
| `PING` | 898 |
| `canary_env` | 804 |


_Generated from first-party honeypot capture. CC BY 4.0._
