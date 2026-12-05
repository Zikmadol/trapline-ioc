# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7328 attackers** · **6,282,259 hostile actions** · covering 84 day(s) through 2026-12-05

| signal | count |
|---|---|
| GPU / AI-hardware probing | 381 |
| Used a planted canary credential | 351 |
| Seen on more than one sensor | 598 |
| Stage-2 hosts named in payloads | 82 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13861 |
| `ssh-bruteforce` | 2180 |
| `ssh-exploit` | 1514 |
| `redis-exploit` | 1449 |
| `mcp-abuse` | 409 |
| `llamacpp-abuse` | 337 |
| `litellm-key-replay` | 310 |
| `docker-abuse` | 265 |
| `ollama-abuse` | 195 |
| `jupyter-abuse` | 66 |
| `litellm-abuse` | 47 |
| `vllm-abuse` | 41 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3890 |
| `redis` | 1487 |
| `mcp` | 913 |
| `llamacpp` | 819 |
| `litellm` | 586 |
| `vllm` | 581 |
| `docker` | 447 |
| `jupyter` | 407 |
| `ollama` | 360 |
| `hfhub` | 320 |
| `php` | 241 |
| `ray` | 91 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2146 |
| `345gs5662d34` | 1109 |
| `admin` | 1014 |
| `ubuntu` | 444 |
| `guest` | 263 |
| `ftpuser` | 263 |
| `user` | 231 |
| `test` | 180 |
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
| `admin` | 462 |
| `12345678` | 440 |
| `12345` | 389 |
| `1` | 316 |
| `admin123` | 287 |
| `P@ssw0rd` | 276 |
| `password` | 183 |
| `1111` | 176 |
| `123456789` | 164 |
| `admin@123` | 162 |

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
| `INFO` | 1066 |
| `PING` | 877 |
| `canary_env` | 768 |


_Generated from first-party honeypot capture. CC BY 4.0._
