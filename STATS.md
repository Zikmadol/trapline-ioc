# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6921 attackers** · **1,892,247 hostile actions** · covering 96 day(s) through 2026-12-17

| signal | count |
|---|---|
| GPU / AI-hardware probing | 419 |
| Used a planted canary credential | 495 |
| Seen on more than one sensor | 363 |
| Stage-2 hosts named in payloads | 69 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14600 |
| `ssh-bruteforce` | 2432 |
| `ssh-exploit` | 1545 |
| `mcp-abuse` | 470 |
| `llamacpp-abuse` | 407 |
| `litellm-key-replay` | 360 |
| `docker-abuse` | 333 |
| `ollama-abuse` | 237 |
| `redis-exploit` | 232 |
| `jupyter-abuse` | 80 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4037 |
| `mcp` | 873 |
| `llamacpp` | 750 |
| `litellm` | 555 |
| `vllm` | 463 |
| `docker` | 447 |
| `ollama` | 373 |
| `jupyter` | 263 |
| `redis` | 246 |
| `hfhub` | 177 |
| `php` | 158 |
| `ray` | 112 |
| `iis` | 22 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2227 |
| `345gs5662d34` | 1109 |
| `admin` | 1075 |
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
| `admin` | 516 |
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
| `canary_env` | 880 |
| `chat` | 341 |
| `container_create` | 289 |


_Generated from first-party honeypot capture. CC BY 4.0._
