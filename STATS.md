# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6959 attackers** · **1,894,508 hostile actions** · covering 97 day(s) through 2026-12-18

| signal | count |
|---|---|
| GPU / AI-hardware probing | 421 |
| Used a planted canary credential | 500 |
| Seen on more than one sensor | 365 |
| Stage-2 hosts named in payloads | 70 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14615 |
| `ssh-bruteforce` | 2436 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 473 |
| `llamacpp-abuse` | 409 |
| `litellm-key-replay` | 362 |
| `docker-abuse` | 335 |
| `redis-exploit` | 238 |
| `ollama-abuse` | 237 |
| `jupyter-abuse` | 81 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4042 |
| `mcp` | 879 |
| `llamacpp` | 758 |
| `litellm` | 561 |
| `vllm` | 471 |
| `docker` | 450 |
| `ollama` | 378 |
| `jupyter` | 267 |
| `redis` | 252 |
| `hfhub` | 181 |
| `php` | 163 |
| `ray` | 115 |
| `iis` | 28 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2230 |
| `345gs5662d34` | 1109 |
| `admin` | 1076 |
| `ubuntu` | 468 |
| `guest` | 292 |
| `ftpuser` | 288 |
| `user` | 234 |
| `ftp` | 200 |
| `config` | 184 |
| `test` | 181 |
| `george` | 164 |
| `bin` | 163 |
| `1234` | 161 |
| `anton` | 160 |
| `installer` | 160 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1173 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 603 |
| `admin` | 519 |
| `12345678` | 466 |
| `12345` | 419 |
| `1` | 323 |
| `admin123` | 319 |
| `P@ssw0rd` | 303 |
| `1111` | 201 |
| `password` | 188 |
| `admin@123` | 188 |
| `abc123` | 184 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1707 |
| `cat` | 1448 |
| `cd` | 1445 |
| `echo` | 1439 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1252 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 881 |
| `chat` | 344 |
| `container_create` | 290 |


_Generated from first-party honeypot capture. CC BY 4.0._
