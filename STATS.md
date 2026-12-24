# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7838 attackers** · **1,953,535 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 458 |
| Used a planted canary credential | 603 |
| Seen on more than one sensor | 429 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14811 |
| `ssh-bruteforce` | 2642 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 494 |
| `llamacpp-abuse` | 444 |
| `litellm-key-replay` | 434 |
| `docker-abuse` | 391 |
| `redis-exploit` | 344 |
| `ollama-abuse` | 258 |
| `php-nemesiis` | 111 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 78 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4280 |
| `mcp` | 967 |
| `llamacpp` | 869 |
| `litellm` | 677 |
| `docker` | 565 |
| `vllm` | 547 |
| `ollama` | 487 |
| `redis` | 362 |
| `jupyter` | 328 |
| `php` | 269 |
| `hfhub` | 220 |
| `iis` | 160 |
| `ray` | 148 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2418 |
| `admin` | 1144 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 473 |
| `guest` | 307 |
| `ftpuser` | 302 |
| `user` | 237 |
| `ftp` | 214 |
| `config` | 198 |
| `test` | 180 |
| `george` | 178 |
| `bin` | 177 |
| `1234` | 175 |
| `anton` | 174 |
| `installer` | 174 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1227 |
| `345gs5662d34` | 1098 |
| `3245gs5662d34` | 1091 |
| `123` | 727 |
| `1234` | 674 |
| `admin` | 546 |
| `12345678` | 512 |
| `12345` | 433 |
| `admin123` | 334 |
| `1` | 331 |
| `P@ssw0rd` | 317 |
| `1111` | 218 |
| `admin@123` | 202 |
| `abc123` | 198 |
| `abcd1234` | 197 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1731 |
| `cat` | 1465 |
| `echo` | 1460 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1235 |
| `whoami` | 1232 |
| `df` | 1230 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 935 |
| `chat` | 430 |
| `container_create` | 351 |


_Generated from first-party honeypot capture. CC BY 4.0._
