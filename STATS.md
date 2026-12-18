# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6981 attackers** · **1,895,047 hostile actions** · covering 97 day(s) through 2026-12-18

| signal | count |
|---|---|
| GPU / AI-hardware probing | 422 |
| Used a planted canary credential | 506 |
| Seen on more than one sensor | 367 |
| Stage-2 hosts named in payloads | 70 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14627 |
| `ssh-bruteforce` | 2438 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 473 |
| `llamacpp-abuse` | 411 |
| `litellm-key-replay` | 363 |
| `docker-abuse` | 335 |
| `redis-exploit` | 244 |
| `ollama-abuse` | 237 |
| `jupyter-abuse` | 82 |
| `litellm-abuse` | 56 |
| `php-nemesiis` | 52 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4045 |
| `mcp` | 881 |
| `llamacpp` | 764 |
| `litellm` | 564 |
| `vllm` | 474 |
| `docker` | 451 |
| `ollama` | 380 |
| `jupyter` | 269 |
| `redis` | 258 |
| `hfhub` | 182 |
| `php` | 166 |
| `ray` | 116 |
| `iis` | 32 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2230 |
| `345gs5662d34` | 1109 |
| `admin` | 1078 |
| `ubuntu` | 468 |
| `guest` | 293 |
| `ftpuser` | 289 |
| `user` | 234 |
| `ftp` | 201 |
| `config` | 185 |
| `test` | 181 |
| `george` | 165 |
| `bin` | 164 |
| `1234` | 162 |
| `anton` | 161 |
| `installer` | 161 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1174 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 604 |
| `admin` | 521 |
| `12345678` | 467 |
| `12345` | 420 |
| `1` | 323 |
| `admin123` | 320 |
| `P@ssw0rd` | 304 |
| `1111` | 202 |
| `admin@123` | 189 |
| `password` | 188 |
| `abc123` | 185 |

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
| `chat` | 346 |
| `container_create` | 290 |


_Generated from first-party honeypot capture. CC BY 4.0._
