# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8266 attackers** · **1,999,284 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 508 |
| Used a planted canary credential | 633 |
| Seen on more than one sensor | 470 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14876 |
| `ssh-bruteforce` | 2771 |
| `ssh-exploit` | 1534 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 458 |
| `docker-abuse` | 444 |
| `litellm-key-replay` | 443 |
| `redis-exploit` | 412 |
| `ollama-abuse` | 284 |
| `php-nemesiis` | 153 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 92 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4418 |
| `mcp` | 1011 |
| `llamacpp` | 934 |
| `litellm` | 721 |
| `docker` | 621 |
| `vllm` | 594 |
| `ollama` | 530 |
| `redis` | 432 |
| `jupyter` | 371 |
| `php` | 328 |
| `hfhub` | 243 |
| `iis` | 217 |
| `ray` | 159 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2455 |
| `admin` | 1178 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 471 |
| `guest` | 315 |
| `ftpuser` | 314 |
| `user` | 240 |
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
| `123456` | 1316 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 785 |
| `1234` | 696 |
| `admin` | 559 |
| `12345678` | 530 |
| `12345` | 447 |
| `admin123` | 342 |
| `1` | 341 |
| `P@ssw0rd` | 338 |
| `1111` | 226 |
| `admin@123` | 210 |
| `abc123` | 206 |
| `abcd1234` | 205 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1753 |
| `cat` | 1484 |
| `echo` | 1482 |
| `cd` | 1451 |
| `crontab` | 1376 |
| `lscpu` | 1369 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 978 |
| `chat` | 466 |
| `container_create` | 406 |


_Generated from first-party honeypot capture. CC BY 4.0._
