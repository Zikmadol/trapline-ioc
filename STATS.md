# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7353 attackers** · **6,295,449 hostile actions** · covering 85 day(s) through 2026-12-06

| signal | count |
|---|---|
| GPU / AI-hardware probing | 382 |
| Used a planted canary credential | 351 |
| Seen on more than one sensor | 601 |
| Stage-2 hosts named in payloads | 83 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13872 |
| `ssh-bruteforce` | 2181 |
| `ssh-exploit` | 1514 |
| `redis-exploit` | 1454 |
| `mcp-abuse` | 409 |
| `llamacpp-abuse` | 341 |
| `litellm-key-replay` | 316 |
| `docker-abuse` | 266 |
| `ollama-abuse` | 196 |
| `jupyter-abuse` | 67 |
| `litellm-abuse` | 48 |
| `vllm-abuse` | 44 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3891 |
| `redis` | 1493 |
| `mcp` | 917 |
| `llamacpp` | 829 |
| `litellm` | 592 |
| `vllm` | 586 |
| `docker` | 448 |
| `jupyter` | 419 |
| `ollama` | 361 |
| `hfhub` | 322 |
| `php` | 241 |
| `ray` | 92 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2146 |
| `345gs5662d34` | 1109 |
| `admin` | 1015 |
| `ubuntu` | 444 |
| `guest` | 263 |
| `ftpuser` | 263 |
| `user` | 231 |
| `test` | 179 |
| `ftp` | 172 |
| `config` | 157 |
| `george` | 139 |
| `bin` | 138 |
| `deploy` | 136 |
| `1234` | 136 |
| `anton` | 135 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1116 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 675 |
| `1234` | 572 |
| `admin` | 463 |
| `12345678` | 440 |
| `12345` | 389 |
| `1` | 316 |
| `admin123` | 285 |
| `P@ssw0rd` | 277 |
| `password` | 183 |
| `1111` | 176 |
| `123456789` | 164 |
| `admin@123` | 161 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1673 |
| `cd` | 1439 |
| `cat` | 1431 |
| `echo` | 1417 |
| `crontab` | 1360 |
| `lscpu` | 1352 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1071 |
| `PING` | 879 |
| `canary_env` | 774 |


_Generated from first-party honeypot capture. CC BY 4.0._
