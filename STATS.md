# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6742 attackers** · **1,873,998 hostile actions** · covering 94 day(s) through 2026-12-15

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 462 |
| Seen on more than one sensor | 340 |
| Stage-2 hosts named in payloads | 63 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14542 |
| `ssh-bruteforce` | 2407 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 462 |
| `llamacpp-abuse` | 401 |
| `litellm-key-replay` | 353 |
| `docker-abuse` | 324 |
| `ollama-abuse` | 228 |
| `redis-exploit` | 193 |
| `jupyter-abuse` | 77 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4000 |
| `mcp` | 847 |
| `llamacpp` | 721 |
| `litellm` | 530 |
| `vllm` | 439 |
| `docker` | 424 |
| `ollama` | 350 |
| `jupyter` | 244 |
| `redis` | 204 |
| `hfhub` | 158 |
| `php` | 144 |
| `ray` | 102 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2211 |
| `345gs5662d34` | 1109 |
| `admin` | 1062 |
| `ubuntu` | 466 |
| `guest` | 286 |
| `ftpuser` | 282 |
| `user` | 234 |
| `ftp` | 193 |
| `test` | 181 |
| `config` | 178 |
| `george` | 158 |
| `bin` | 157 |
| `1234` | 155 |
| `anton` | 154 |
| `installer` | 154 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1164 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 596 |
| `admin` | 502 |
| `12345678` | 459 |
| `12345` | 413 |
| `1` | 322 |
| `admin123` | 311 |
| `P@ssw0rd` | 297 |
| `1111` | 195 |
| `password` | 184 |
| `admin@123` | 182 |
| `abcd1234` | 178 |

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
| `container_create` | 279 |


_Generated from first-party honeypot capture. CC BY 4.0._
