# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6654 attackers** · **1,853,965 hostile actions** · covering 93 day(s) through 2026-12-14

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 447 |
| Seen on more than one sensor | 332 |
| Stage-2 hosts named in payloads | 63 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14477 |
| `ssh-bruteforce` | 2402 |
| `ssh-exploit` | 1539 |
| `mcp-abuse` | 435 |
| `llamacpp-abuse` | 398 |
| `litellm-key-replay` | 353 |
| `docker-abuse` | 321 |
| `ollama-abuse` | 222 |
| `redis-exploit` | 179 |
| `jupyter-abuse` | 78 |
| `litellm-abuse` | 55 |
| `vllm-abuse` | 49 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3993 |
| `mcp` | 816 |
| `llamacpp` | 714 |
| `litellm` | 528 |
| `vllm` | 436 |
| `docker` | 418 |
| `ollama` | 342 |
| `jupyter` | 241 |
| `redis` | 189 |
| `hfhub` | 155 |
| `php` | 134 |
| `ray` | 93 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2208 |
| `345gs5662d34` | 1109 |
| `admin` | 1060 |
| `ubuntu` | 466 |
| `guest` | 286 |
| `ftpuser` | 282 |
| `user` | 234 |
| `ftp` | 193 |
| `test` | 181 |
| `config` | 177 |
| `george` | 158 |
| `bin` | 157 |
| `1234` | 155 |
| `anton` | 154 |
| `installer` | 154 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1163 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 700 |
| `1234` | 596 |
| `admin` | 500 |
| `12345678` | 459 |
| `12345` | 413 |
| `1` | 322 |
| `admin123` | 310 |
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
| `echo` | 1433 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1250 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 859 |
| `chat` | 318 |
| `container_create` | 278 |


_Generated from first-party honeypot capture. CC BY 4.0._
