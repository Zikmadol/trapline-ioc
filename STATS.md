# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6855 attackers** · **1,888,214 hostile actions** · covering 96 day(s) through 2026-12-17

| signal | count |
|---|---|
| GPU / AI-hardware probing | 418 |
| Used a planted canary credential | 474 |
| Seen on more than one sensor | 354 |
| Stage-2 hosts named in payloads | 66 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14564 |
| `ssh-bruteforce` | 2424 |
| `ssh-exploit` | 1543 |
| `mcp-abuse` | 466 |
| `llamacpp-abuse` | 403 |
| `litellm-key-replay` | 357 |
| `docker-abuse` | 332 |
| `ollama-abuse` | 234 |
| `redis-exploit` | 220 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 57 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4025 |
| `mcp` | 862 |
| `llamacpp` | 736 |
| `litellm` | 545 |
| `vllm` | 453 |
| `docker` | 440 |
| `ollama` | 365 |
| `jupyter` | 254 |
| `redis` | 233 |
| `hfhub` | 170 |
| `php` | 153 |
| `ray` | 109 |
| `iis` | 9 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2223 |
| `345gs5662d34` | 1109 |
| `admin` | 1069 |
| `ubuntu` | 467 |
| `guest` | 290 |
| `ftpuser` | 286 |
| `user` | 234 |
| `ftp` | 197 |
| `config` | 182 |
| `test` | 181 |
| `george` | 162 |
| `bin` | 161 |
| `1234` | 159 |
| `anton` | 158 |
| `installer` | 158 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1169 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 600 |
| `admin` | 510 |
| `12345678` | 463 |
| `12345` | 417 |
| `1` | 323 |
| `admin123` | 316 |
| `P@ssw0rd` | 301 |
| `1111` | 199 |
| `admin@123` | 186 |
| `password` | 185 |
| `abcd1234` | 182 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1705 |
| `cat` | 1447 |
| `cd` | 1445 |
| `echo` | 1438 |
| `crontab` | 1368 |
| `lscpu` | 1361 |
| `ls` | 1251 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 873 |
| `chat` | 335 |
| `container_create` | 288 |


_Generated from first-party honeypot capture. CC BY 4.0._
