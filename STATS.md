# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7783 attackers** · **8,800,903 hostile actions** · covering 92 day(s) through 2026-12-13

| signal | count |
|---|---|
| GPU / AI-hardware probing | 409 |
| Used a planted canary credential | 443 |
| Seen on more than one sensor | 525 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14404 |
| `ssh-bruteforce` | 2380 |
| `ssh-exploit` | 1535 |
| `redis-exploit` | 1373 |
| `mcp-abuse` | 431 |
| `llamacpp-abuse` | 390 |
| `litellm-key-replay` | 344 |
| `docker-abuse` | 304 |
| `ollama-abuse` | 217 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 52 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4069 |
| `redis` | 1421 |
| `mcp` | 950 |
| `llamacpp` | 877 |
| `litellm` | 642 |
| `vllm` | 579 |
| `docker` | 468 |
| `jupyter` | 407 |
| `ollama` | 376 |
| `hfhub` | 291 |
| `php` | 205 |
| `ray` | 119 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2205 |
| `345gs5662d34` | 1109 |
| `admin` | 1054 |
| `ubuntu` | 463 |
| `guest` | 282 |
| `ftpuser` | 277 |
| `user` | 233 |
| `ftp` | 188 |
| `test` | 181 |
| `config` | 173 |
| `george` | 154 |
| `bin` | 153 |
| `1234` | 151 |
| `anton` | 150 |
| `installer` | 150 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1157 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 591 |
| `admin` | 495 |
| `12345678` | 456 |
| `12345` | 409 |
| `1` | 318 |
| `admin123` | 306 |
| `P@ssw0rd` | 293 |
| `1111` | 191 |
| `password` | 185 |
| `admin@123` | 177 |
| `abcd1234` | 174 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1698 |
| `cd` | 1444 |
| `cat` | 1443 |
| `echo` | 1429 |
| `crontab` | 1365 |
| `lscpu` | 1358 |
| `ls` | 1247 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 964 |
| `canary_env` | 848 |
| `PING` | 828 |


_Generated from first-party honeypot capture. CC BY 4.0._
