# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7332 attackers** · **1,911,074 hostile actions** · covering 100 day(s) through 2026-12-21

| signal | count |
|---|---|
| GPU / AI-hardware probing | 429 |
| Used a planted canary credential | 553 |
| Seen on more than one sensor | 396 |
| Stage-2 hosts named in payloads | 86 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14728 |
| `ssh-bruteforce` | 2483 |
| `ssh-exploit` | 1544 |
| `mcp-abuse` | 487 |
| `llamacpp-abuse` | 426 |
| `litellm-key-replay` | 380 |
| `docker-abuse` | 351 |
| `redis-exploit` | 292 |
| `ollama-abuse` | 249 |
| `jupyter-abuse` | 88 |
| `php-nemesiis` | 86 |
| `ollama-key-replay` | 73 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4102 |
| `mcp` | 934 |
| `llamacpp` | 826 |
| `litellm` | 604 |
| `vllm` | 517 |
| `docker` | 475 |
| `ollama` | 468 |
| `redis` | 311 |
| `jupyter` | 303 |
| `php` | 213 |
| `hfhub` | 204 |
| `ray` | 141 |
| `iis` | 95 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2270 |
| `345gs5662d34` | 1109 |
| `admin` | 1088 |
| `ubuntu` | 468 |
| `guest` | 299 |
| `ftpuser` | 295 |
| `user` | 235 |
| `ftp` | 207 |
| `config` | 191 |
| `test` | 180 |
| `george` | 171 |
| `bin` | 170 |
| `1234` | 168 |
| `anton` | 167 |
| `installer` | 167 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1187 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 703 |
| `1234` | 611 |
| `admin` | 533 |
| `12345678` | 476 |
| `12345` | 426 |
| `admin123` | 326 |
| `1` | 325 |
| `P@ssw0rd` | 308 |
| `1111` | 210 |
| `admin@123` | 195 |
| `abc123` | 191 |
| `abcd1234` | 191 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1717 |
| `cat` | 1454 |
| `echo` | 1448 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1255 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 912 |
| `chat` | 408 |
| `container_create` | 309 |


_Generated from first-party honeypot capture. CC BY 4.0._
