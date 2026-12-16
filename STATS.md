# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6785 attackers** · **1,875,691 hostile actions** · covering 95 day(s) through 2026-12-16

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 465 |
| Seen on more than one sensor | 345 |
| Stage-2 hosts named in payloads | 64 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14548 |
| `ssh-bruteforce` | 2415 |
| `ssh-exploit` | 1541 |
| `mcp-abuse` | 463 |
| `llamacpp-abuse` | 402 |
| `litellm-key-replay` | 354 |
| `docker-abuse` | 328 |
| `ollama-abuse` | 230 |
| `redis-exploit` | 206 |
| `jupyter-abuse` | 77 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4013 |
| `mcp` | 852 |
| `llamacpp` | 726 |
| `litellm` | 536 |
| `vllm` | 446 |
| `docker` | 429 |
| `ollama` | 356 |
| `jupyter` | 247 |
| `redis` | 218 |
| `hfhub` | 163 |
| `php` | 150 |
| `ray` | 105 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2218 |
| `345gs5662d34` | 1109 |
| `admin` | 1064 |
| `ubuntu` | 467 |
| `guest` | 288 |
| `ftpuser` | 284 |
| `user` | 234 |
| `ftp` | 195 |
| `test` | 181 |
| `config` | 180 |
| `george` | 160 |
| `bin` | 159 |
| `1234` | 157 |
| `anton` | 156 |
| `installer` | 156 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1167 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 598 |
| `admin` | 506 |
| `12345678` | 461 |
| `12345` | 415 |
| `1` | 322 |
| `admin123` | 314 |
| `P@ssw0rd` | 299 |
| `1111` | 197 |
| `password` | 185 |
| `admin@123` | 184 |
| `abcd1234` | 180 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1703 |
| `cat` | 1447 |
| `cd` | 1445 |
| `echo` | 1436 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1251 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 868 |
| `chat` | 327 |
| `container_create` | 283 |


_Generated from first-party honeypot capture. CC BY 4.0._
