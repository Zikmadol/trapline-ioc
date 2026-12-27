# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8273 attackers** · **2,001,667 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 511 |
| Used a planted canary credential | 633 |
| Seen on more than one sensor | 471 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14877 |
| `ssh-bruteforce` | 2775 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 458 |
| `docker-abuse` | 446 |
| `litellm-key-replay` | 443 |
| `redis-exploit` | 412 |
| `ollama-abuse` | 284 |
| `php-nemesiis` | 153 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 92 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4422 |
| `mcp` | 1011 |
| `llamacpp` | 934 |
| `litellm` | 721 |
| `docker` | 623 |
| `vllm` | 595 |
| `ollama` | 530 |
| `redis` | 432 |
| `jupyter` | 371 |
| `php` | 328 |
| `hfhub` | 243 |
| `iis` | 218 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2456 |
| `admin` | 1181 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 473 |
| `guest` | 315 |
| `ftpuser` | 314 |
| `user` | 239 |
| `ftp` | 222 |
| `config` | 206 |
| `bin` | 187 |
| `george` | 187 |
| `test` | 185 |
| `1234` | 183 |
| `anton` | 183 |
| `guest1` | 182 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1321 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 788 |
| `1234` | 698 |
| `admin` | 559 |
| `12345678` | 531 |
| `12345` | 449 |
| `1` | 344 |
| `admin123` | 342 |
| `P@ssw0rd` | 338 |
| `1111` | 226 |
| `admin@123` | 210 |
| `abc123` | 206 |
| `abcd1234` | 205 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1755 |
| `cat` | 1484 |
| `echo` | 1483 |
| `cd` | 1451 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 978 |
| `chat` | 466 |
| `container_create` | 408 |


_Generated from first-party honeypot capture. CC BY 4.0._
