# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8781 attackers** · **2,055,057 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 550 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 520 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15062 |
| `ssh-bruteforce` | 2955 |
| `ssh-exploit` | 1533 |
| `mcp-abuse` | 514 |
| `redis-exploit` | 513 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 478 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 299 |
| `php-nemesiis` | 186 |
| `iis-nemesiis` | 126 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4611 |
| `mcp` | 1047 |
| `llamacpp` | 978 |
| `litellm` | 753 |
| `docker` | 684 |
| `vllm` | 626 |
| `ollama` | 565 |
| `redis` | 536 |
| `php` | 396 |
| `jupyter` | 396 |
| `iis` | 275 |
| `hfhub` | 264 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2548 |
| `admin` | 1281 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 507 |
| `ftpuser` | 340 |
| `guest` | 329 |
| `user` | 256 |
| `ftp` | 231 |
| `config` | 213 |
| `test` | 201 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1413 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 846 |
| `1234` | 761 |
| `admin` | 584 |
| `12345678` | 565 |
| `12345` | 482 |
| `1` | 377 |
| `admin123` | 357 |
| `P@ssw0rd` | 355 |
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
| `ls` | 1274 |
| `free` | 1241 |
| `whoami` | 1236 |
| `df` | 1234 |
| `top` | 1232 |
| `w` | 1231 |
| `canary_env` | 998 |
| `chat` | 501 |
| `container_create` | 463 |


_Generated from first-party honeypot capture. CC BY 4.0._
