# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7783 attackers** · **1,948,289 hostile actions** · covering 103 day(s) through 2026-12-24

| signal | count |
|---|---|
| GPU / AI-hardware probing | 456 |
| Used a planted canary credential | 591 |
| Seen on more than one sensor | 424 |
| Stage-2 hosts named in payloads | 95 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14797 |
| `ssh-bruteforce` | 2614 |
| `ssh-exploit` | 1543 |
| `mcp-abuse` | 494 |
| `llamacpp-abuse` | 440 |
| `litellm-key-replay` | 433 |
| `docker-abuse` | 389 |
| `redis-exploit` | 339 |
| `ollama-abuse` | 258 |
| `php-nemesiis` | 109 |
| `jupyter-abuse` | 92 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4255 |
| `mcp` | 963 |
| `llamacpp` | 861 |
| `litellm` | 674 |
| `docker` | 559 |
| `vllm` | 542 |
| `ollama` | 484 |
| `redis` | 357 |
| `jupyter` | 324 |
| `php` | 265 |
| `hfhub` | 217 |
| `iis` | 150 |
| `ray` | 147 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2394 |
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
| `345gs5662d34` | 1099 |
| `3245gs5662d34` | 1092 |
| `123` | 726 |
| `1234` | 674 |
| `admin` | 545 |
| `12345678` | 512 |
| `12345` | 433 |
| `admin123` | 334 |
| `1` | 331 |
| `P@ssw0rd` | 317 |
| `1111` | 218 |
| `admin@123` | 202 |
| `abc123` | 198 |
| `abcd1234` | 198 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1730 |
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
| `canary_env` | 933 |
| `chat` | 429 |
| `container_create` | 348 |


_Generated from first-party honeypot capture. CC BY 4.0._
