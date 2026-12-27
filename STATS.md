# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8254 attackers** · **1,998,625 hostile actions** · covering 106 day(s) through 2026-12-27

| signal | count |
|---|---|
| GPU / AI-hardware probing | 506 |
| Used a planted canary credential | 632 |
| Seen on more than one sensor | 469 |
| Stage-2 hosts named in payloads | 99 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14873 |
| `ssh-bruteforce` | 2768 |
| `ssh-exploit` | 1535 |
| `mcp-abuse` | 503 |
| `llamacpp-abuse` | 458 |
| `litellm-key-replay` | 443 |
| `docker-abuse` | 442 |
| `redis-exploit` | 410 |
| `ollama-abuse` | 283 |
| `php-nemesiis` | 152 |
| `jupyter-abuse` | 106 |
| `iis-nemesiis` | 92 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4416 |
| `mcp` | 1010 |
| `llamacpp` | 934 |
| `litellm` | 719 |
| `docker` | 619 |
| `vllm` | 592 |
| `ollama` | 529 |
| `redis` | 430 |
| `jupyter` | 371 |
| `php` | 326 |
| `hfhub` | 242 |
| `iis` | 217 |
| `ray` | 158 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2455 |
| `admin` | 1176 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 473 |
| `guest` | 314 |
| `ftpuser` | 312 |
| `user` | 241 |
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
| `123456` | 1314 |
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 783 |
| `1234` | 693 |
| `admin` | 558 |
| `12345678` | 529 |
| `12345` | 445 |
| `admin123` | 341 |
| `1` | 340 |
| `P@ssw0rd` | 336 |
| `1111` | 225 |
| `admin@123` | 209 |
| `abc123` | 205 |
| `abcd1234` | 204 |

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
| `canary_env` | 977 |
| `chat` | 466 |
| `container_create` | 404 |


_Generated from first-party honeypot capture. CC BY 4.0._
