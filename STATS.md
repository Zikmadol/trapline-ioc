# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7582 attackers** · **1,929,541 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 449 |
| Used a planted canary credential | 586 |
| Seen on more than one sensor | 415 |
| Stage-2 hosts named in payloads | 91 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14786 |
| `ssh-bruteforce` | 2569 |
| `ssh-exploit` | 1549 |
| `mcp-abuse` | 491 |
| `llamacpp-abuse` | 435 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 378 |
| `redis-exploit` | 322 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 103 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4210 |
| `mcp` | 951 |
| `llamacpp` | 849 |
| `litellm` | 623 |
| `vllm` | 534 |
| `docker` | 516 |
| `ollama` | 480 |
| `redis` | 340 |
| `jupyter` | 314 |
| `php` | 256 |
| `hfhub` | 210 |
| `ray` | 146 |
| `iis` | 116 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2354 |
| `admin` | 1109 |
| `345gs5662d34` | 1109 |
| `ubuntu` | 472 |
| `guest` | 303 |
| `ftpuser` | 299 |
| `user` | 236 |
| `ftp` | 211 |
| `config` | 195 |
| `test` | 180 |
| `george` | 175 |
| `bin` | 174 |
| `1234` | 172 |
| `anton` | 171 |
| `installer` | 171 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1217 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1095 |
| `123` | 724 |
| `1234` | 639 |
| `admin` | 539 |
| `12345678` | 505 |
| `12345` | 430 |
| `admin123` | 331 |
| `1` | 328 |
| `P@ssw0rd` | 311 |
| `1111` | 215 |
| `admin@123` | 199 |
| `abc123` | 195 |
| `abcd1234` | 195 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1726 |
| `cat` | 1462 |
| `echo` | 1456 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1259 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 927 |
| `chat` | 423 |
| `container_create` | 338 |


_Generated from first-party honeypot capture. CC BY 4.0._
