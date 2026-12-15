# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6727 attackers** · **1,873,339 hostile actions** · covering 94 day(s) through 2026-12-15

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 459 |
| Seen on more than one sensor | 339 |
| Stage-2 hosts named in payloads | 63 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14537 |
| `ssh-bruteforce` | 2407 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 461 |
| `llamacpp-abuse` | 399 |
| `litellm-key-replay` | 353 |
| `docker-abuse` | 324 |
| `ollama-abuse` | 227 |
| `redis-exploit` | 187 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4000 |
| `mcp` | 845 |
| `llamacpp` | 717 |
| `litellm` | 529 |
| `vllm` | 437 |
| `docker` | 424 |
| `ollama` | 348 |
| `jupyter` | 243 |
| `redis` | 198 |
| `hfhub` | 157 |
| `php` | 141 |
| `ray` | 101 |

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
| `123` | 701 |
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
| `canary_env` | 862 |
| `chat` | 322 |
| `container_create` | 279 |


_Generated from first-party honeypot capture. CC BY 4.0._
