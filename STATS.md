# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8811 attackers** · **2,062,989 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 552 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 523 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15069 |
| `ssh-bruteforce` | 2964 |
| `ssh-exploit` | 1535 |
| `redis-exploit` | 522 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 492 |
| `llamacpp-abuse` | 479 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 300 |
| `php-nemesiis` | 189 |
| `iis-nemesiis` | 130 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4623 |
| `mcp` | 1049 |
| `llamacpp` | 985 |
| `litellm` | 755 |
| `docker` | 686 |
| `vllm` | 630 |
| `ollama` | 568 |
| `redis` | 545 |
| `php` | 400 |
| `jupyter` | 400 |
| `iis` | 282 |
| `hfhub` | 269 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2556 |
| `admin` | 1287 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 511 |
| `ftpuser` | 341 |
| `guest` | 329 |
| `user` | 258 |
| `ftp` | 231 |
| `config` | 213 |
| `test` | 205 |
| `george` | 195 |
| `bin` | 194 |
| `1234` | 190 |
| `anton` | 190 |
| `installer` | 190 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1422 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 850 |
| `1234` | 763 |
| `admin` | 587 |
| `12345678` | 566 |
| `12345` | 485 |
| `1` | 379 |
| `admin123` | 358 |
| `P@ssw0rd` | 357 |
| `1111` | 237 |
| `admin@123` | 219 |
| `abc123` | 214 |
| `abcd1234` | 212 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1774 |
| `echo` | 1498 |
| `cat` | 1495 |
| `cd` | 1455 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1277 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 998 |
| `chat` | 504 |
| `container_create` | 465 |


_Generated from first-party honeypot capture. CC BY 4.0._
