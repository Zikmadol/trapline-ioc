# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7825 attackers** · **1,952,459 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 458 |
| Used a planted canary credential | 596 |
| Seen on more than one sensor | 428 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14804 |
| `ssh-bruteforce` | 2638 |
| `ssh-exploit` | 1538 |
| `mcp-abuse` | 494 |
| `llamacpp-abuse` | 444 |
| `litellm-key-replay` | 434 |
| `docker-abuse` | 391 |
| `redis-exploit` | 343 |
| `ollama-abuse` | 258 |
| `php-nemesiis` | 110 |
| `jupyter-abuse` | 92 |
| `iis-nemesiis` | 78 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4276 |
| `mcp` | 967 |
| `llamacpp` | 869 |
| `litellm` | 676 |
| `docker` | 565 |
| `vllm` | 546 |
| `ollama` | 486 |
| `redis` | 361 |
| `jupyter` | 327 |
| `php` | 268 |
| `hfhub` | 220 |
| `iis` | 160 |
| `ray` | 148 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2414 |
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
| `container_create` | 350 |


_Generated from first-party honeypot capture. CC BY 4.0._
