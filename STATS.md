# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6879 attackers** · **1,888,908 hostile actions** · covering 96 day(s) through 2026-12-17

| signal | count |
|---|---|
| GPU / AI-hardware probing | 418 |
| Used a planted canary credential | 483 |
| Seen on more than one sensor | 357 |
| Stage-2 hosts named in payloads | 67 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14576 |
| `ssh-bruteforce` | 2428 |
| `ssh-exploit` | 1543 |
| `mcp-abuse` | 468 |
| `llamacpp-abuse` | 403 |
| `litellm-key-replay` | 358 |
| `docker-abuse` | 333 |
| `ollama-abuse` | 234 |
| `redis-exploit` | 225 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 57 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4030 |
| `mcp` | 866 |
| `llamacpp` | 740 |
| `litellm` | 548 |
| `vllm` | 457 |
| `docker` | 443 |
| `ollama` | 367 |
| `jupyter` | 257 |
| `redis` | 238 |
| `hfhub` | 172 |
| `php` | 154 |
| `ray` | 109 |
| `iis` | 11 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2225 |
| `345gs5662d34` | 1109 |
| `admin` | 1072 |
| `ubuntu` | 468 |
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
| `123456` | 1170 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 601 |
| `admin` | 513 |
| `12345678` | 464 |
| `12345` | 417 |
| `1` | 323 |
| `admin123` | 317 |
| `P@ssw0rd` | 301 |
| `1111` | 199 |
| `password` | 188 |
| `admin@123` | 186 |
| `abc123` | 182 |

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
| `canary_env` | 875 |
| `chat` | 335 |
| `container_create` | 288 |


_Generated from first-party honeypot capture. CC BY 4.0._
