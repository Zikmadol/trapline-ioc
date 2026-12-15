# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6748 attackers** · **1,874,135 hostile actions** · covering 94 day(s) through 2026-12-15

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 464 |
| Seen on more than one sensor | 340 |
| Stage-2 hosts named in payloads | 63 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14544 |
| `ssh-bruteforce` | 2409 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 462 |
| `llamacpp-abuse` | 401 |
| `litellm-key-replay` | 353 |
| `docker-abuse` | 325 |
| `ollama-abuse` | 228 |
| `redis-exploit` | 194 |
| `jupyter-abuse` | 77 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4002 |
| `mcp` | 847 |
| `llamacpp` | 721 |
| `litellm` | 530 |
| `vllm` | 439 |
| `docker` | 425 |
| `ollama` | 350 |
| `jupyter` | 244 |
| `redis` | 205 |
| `hfhub` | 159 |
| `php` | 144 |
| `ray` | 102 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2211 |
| `345gs5662d34` | 1109 |
| `admin` | 1063 |
| `ubuntu` | 466 |
| `guest` | 287 |
| `ftpuser` | 283 |
| `user` | 234 |
| `ftp` | 194 |
| `test` | 181 |
| `config` | 179 |
| `george` | 159 |
| `bin` | 158 |
| `1234` | 156 |
| `anton` | 155 |
| `installer` | 155 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1165 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 597 |
| `admin` | 503 |
| `12345678` | 460 |
| `12345` | 414 |
| `1` | 322 |
| `admin123` | 313 |
| `P@ssw0rd` | 298 |
| `1111` | 196 |
| `password` | 184 |
| `admin@123` | 183 |
| `abcd1234` | 179 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1701 |
| `cat` | 1446 |
| `cd` | 1445 |
| `echo` | 1434 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1250 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 864 |
| `chat` | 323 |
| `container_create` | 280 |


_Generated from first-party honeypot capture. CC BY 4.0._
