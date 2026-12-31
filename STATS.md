# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8793 attackers** · **2,056,948 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 550 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 521 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15065 |
| `ssh-bruteforce` | 2961 |
| `ssh-exploit` | 1533 |
| `redis-exploit` | 516 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 479 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 299 |
| `php-nemesiis` | 188 |
| `iis-nemesiis` | 126 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4617 |
| `mcp` | 1047 |
| `llamacpp` | 981 |
| `litellm` | 754 |
| `docker` | 684 |
| `vllm` | 627 |
| `ollama` | 565 |
| `redis` | 539 |
| `php` | 399 |
| `jupyter` | 397 |
| `iis` | 276 |
| `hfhub` | 265 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2552 |
| `admin` | 1283 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 508 |
| `ftpuser` | 340 |
| `guest` | 329 |
| `user` | 257 |
| `ftp` | 231 |
| `config` | 213 |
| `test` | 203 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1416 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 847 |
| `1234` | 762 |
| `admin` | 586 |
| `12345678` | 565 |
| `12345` | 483 |
| `1` | 378 |
| `admin123` | 358 |
| `P@ssw0rd` | 357 |
| `1111` | 237 |
| `admin@123` | 219 |
| `abc123` | 214 |
| `abcd1234` | 212 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1771 |
| `echo` | 1495 |
| `cat` | 1493 |
| `cd` | 1454 |
| `crontab` | 1378 |
| `lscpu` | 1371 |
| `ls` | 1275 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 998 |
| `chat` | 502 |
| `container_create` | 464 |


_Generated from first-party honeypot capture. CC BY 4.0._
