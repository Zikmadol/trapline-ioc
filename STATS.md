# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8241 attackers** · **1,997,574 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 505 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 469 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14873 |
| `ssh-bruteforce` | 2760 |
| `ssh-exploit` | 1536 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 456 |
| `litellm-key-replay` | 442 |
| `docker-abuse` | 441 |
| `redis-exploit` | 410 |
| `ollama-abuse` | 281 |
| `php-nemesiis` | 151 |
| `jupyter-abuse` | 107 |
| `iis-nemesiis` | 92 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4409 |
| `mcp` | 1010 |
| `llamacpp` | 932 |
| `litellm` | 718 |
| `docker` | 618 |
| `vllm` | 592 |
| `ollama` | 527 |
| `redis` | 430 |
| `jupyter` | 371 |
| `php` | 325 |
| `hfhub` | 242 |
| `iis` | 217 |
| `ray` | 157 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2451 |
| `admin` | 1174 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 473 |
| `guest` | 314 |
| `ftpuser` | 312 |
| `user` | 240 |
| `ftp` | 221 |
| `config` | 205 |
| `george` | 186 |
| `bin` | 185 |
| `test` | 182 |
| `1234` | 182 |
| `anton` | 182 |
| `guest1` | 181 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1308 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 779 |
| `1234` | 691 |
| `admin` | 558 |
| `12345678` | 528 |
| `12345` | 444 |
| `admin123` | 341 |
| `1` | 334 |
| `P@ssw0rd` | 333 |
| `1111` | 225 |
| `admin@123` | 209 |
| `abc123` | 205 |
| `abcd1234` | 204 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1752 |
| `cat` | 1483 |
| `echo` | 1481 |
| `cd` | 1450 |
| `crontab` | 1375 |
| `lscpu` | 1368 |
| `ls` | 1263 |
| `free` | 1239 |
| `whoami` | 1234 |
| `df` | 1232 |
| `top` | 1230 |
| `w` | 1229 |
| `canary_env` | 977 |
| `chat` | 462 |
| `container_create` | 403 |


_Generated from first-party honeypot capture. CC BY 4.0._
