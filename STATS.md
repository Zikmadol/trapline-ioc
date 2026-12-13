# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7791 attackers** · **8,801,191 hostile actions** · covering 92 day(s) through 2026-12-13

| signal | count |
|---|---|
| GPU / AI-hardware probing | 410 |
| Used a planted canary credential | 443 |
| Seen on more than one sensor | 526 |
| Stage-2 hosts named in payloads | 97 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14404 |
| `ssh-bruteforce` | 2381 |
| `ssh-exploit` | 1535 |
| `redis-exploit` | 1375 |
| `mcp-abuse` | 431 |
| `llamacpp-abuse` | 391 |
| `litellm-key-replay` | 344 |
| `docker-abuse` | 305 |
| `ollama-abuse` | 217 |
| `jupyter-abuse` | 74 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4070 |
| `redis` | 1423 |
| `mcp` | 950 |
| `llamacpp` | 878 |
| `litellm` | 646 |
| `vllm` | 579 |
| `docker` | 469 |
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
| `admin` | 1055 |
| `ubuntu` | 463 |
| `guest` | 283 |
| `ftpuser` | 278 |
| `user` | 233 |
| `ftp` | 189 |
| `test` | 181 |
| `config` | 174 |
| `george` | 155 |
| `bin` | 154 |
| `1234` | 152 |
| `anton` | 151 |
| `installer` | 151 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1158 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 592 |
| `admin` | 496 |
| `12345678` | 457 |
| `12345` | 410 |
| `1` | 319 |
| `admin123` | 307 |
| `P@ssw0rd` | 294 |
| `1111` | 192 |
| `password` | 185 |
| `admin@123` | 178 |
| `abcd1234` | 175 |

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
| `INFO` | 966 |
| `canary_env` | 853 |
| `PING` | 830 |


_Generated from first-party honeypot capture. CC BY 4.0._
