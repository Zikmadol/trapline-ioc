# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8294 attackers** · **2,006,912 hostile actions** · covering 107 day(s) through 2026-12-28

| signal | count |
|---|---|
| GPU / AI-hardware probing | 515 |
| Used a planted canary credential | 633 |
| Seen on more than one sensor | 472 |
| Stage-2 hosts named in payloads | 101 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14884 |
| `ssh-bruteforce` | 2777 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 505 |
| `llamacpp-abuse` | 458 |
| `docker-abuse` | 450 |
| `litellm-key-replay` | 445 |
| `redis-exploit` | 415 |
| `ollama-abuse` | 285 |
| `php-nemesiis` | 155 |
| `jupyter-abuse` | 105 |
| `iis-nemesiis` | 95 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4425 |
| `mcp` | 1013 |
| `llamacpp` | 935 |
| `litellm` | 723 |
| `docker` | 629 |
| `vllm` | 597 |
| `ollama` | 531 |
| `redis` | 435 |
| `jupyter` | 373 |
| `php` | 330 |
| `hfhub` | 244 |
| `iis` | 223 |
| `ray` | 160 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2459 |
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
| `test` | 184 |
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
| `1234` | 699 |
| `admin` | 559 |
| `12345678` | 531 |
| `12345` | 449 |
| `1` | 343 |
| `admin123` | 342 |
| `P@ssw0rd` | 338 |
| `1111` | 226 |
| `admin@123` | 211 |
| `abc123` | 206 |
| `abcd1234` | 205 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1756 |
| `cat` | 1485 |
| `echo` | 1484 |
| `cd` | 1451 |
| `crontab` | 1377 |
| `lscpu` | 1370 |
| `ls` | 1264 |
| `free` | 1240 |
| `whoami` | 1235 |
| `df` | 1233 |
| `top` | 1231 |
| `w` | 1230 |
| `canary_env` | 980 |
| `chat` | 467 |
| `container_create` | 413 |


_Generated from first-party honeypot capture. CC BY 4.0._
