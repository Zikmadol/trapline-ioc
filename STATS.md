# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8803 attackers** · **2,060,757 hostile actions** · covering 110 day(s) through 2026-12-31

| signal | count |
|---|---|
| GPU / AI-hardware probing | 551 |
| Used a planted canary credential | 691 |
| Seen on more than one sensor | 521 |
| Stage-2 hosts named in payloads | 109 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15067 |
| `ssh-bruteforce` | 2963 |
| `ssh-exploit` | 1535 |
| `redis-exploit` | 519 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 491 |
| `llamacpp-abuse` | 479 |
| `litellm-key-replay` | 453 |
| `ollama-abuse` | 299 |
| `php-nemesiis` | 188 |
| `iis-nemesiis` | 129 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4621 |
| `mcp` | 1047 |
| `llamacpp` | 982 |
| `litellm` | 754 |
| `docker` | 684 |
| `vllm` | 627 |
| `ollama` | 565 |
| `redis` | 542 |
| `php` | 399 |
| `jupyter` | 398 |
| `iis` | 280 |
| `hfhub` | 266 |
| `ray` | 171 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2555 |
| `admin` | 1286 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 509 |
| `ftpuser` | 340 |
| `guest` | 329 |
| `user` | 257 |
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
| `123456` | 1421 |
| `345gs5662d34` | 1094 |
| `3245gs5662d34` | 1090 |
| `123` | 849 |
| `1234` | 763 |
| `admin` | 586 |
| `12345678` | 566 |
| `12345` | 484 |
| `1` | 379 |
| `admin123` | 358 |
| `P@ssw0rd` | 357 |
| `1111` | 237 |
| `admin@123` | 219 |
| `abc123` | 215 |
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
| `chat` | 502 |
| `container_create` | 464 |


_Generated from first-party honeypot capture. CC BY 4.0._
