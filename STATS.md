# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7285 attackers** · **6,255,879 hostile actions** · covering 84 day(s) through 2026-12-05

| signal | count |
|---|---|
| GPU / AI-hardware probing | 381 |
| Used a planted canary credential | 348 |
| Seen on more than one sensor | 591 |
| Stage-2 hosts named in payloads | 81 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13813 |
| `ssh-bruteforce` | 2175 |
| `ssh-exploit` | 1513 |
| `redis-exploit` | 1436 |
| `mcp-abuse` | 406 |
| `llamacpp-abuse` | 327 |
| `litellm-key-replay` | 305 |
| `docker-abuse` | 265 |
| `ollama-abuse` | 194 |
| `jupyter-abuse` | 66 |
| `litellm-abuse` | 45 |
| `vllm-abuse` | 41 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3879 |
| `redis` | 1473 |
| `mcp` | 897 |
| `llamacpp` | 802 |
| `litellm` | 574 |
| `vllm` | 572 |
| `docker` | 444 |
| `jupyter` | 400 |
| `ollama` | 357 |
| `hfhub` | 312 |
| `php` | 240 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2144 |
| `345gs5662d34` | 1109 |
| `admin` | 1011 |
| `ubuntu` | 444 |
| `guest` | 260 |
| `ftpuser` | 260 |
| `user` | 233 |
| `test` | 181 |
| `ftp` | 170 |
| `config` | 154 |
| `george` | 137 |
| `deploy` | 136 |
| `bin` | 136 |
| `1234` | 134 |
| `anton` | 133 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1112 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 675 |
| `1234` | 571 |
| `admin` | 460 |
| `12345678` | 437 |
| `12345` | 386 |
| `1` | 314 |
| `admin123` | 283 |
| `P@ssw0rd` | 272 |
| `password` | 185 |
| `1111` | 174 |
| `123456789` | 163 |
| `admin@123` | 160 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1670 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1415 |
| `crontab` | 1359 |
| `lscpu` | 1351 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1058 |
| `PING` | 871 |
| `canary_env` | 752 |


_Generated from first-party honeypot capture. CC BY 4.0._
