# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**9022 attackers** · **2,076,896 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 562 |
| Used a planted canary credential | 697 |
| Seen on more than one sensor | 540 |
| Stage-2 hosts named in payloads | 114 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15133 |
| `ssh-bruteforce` | 3033 |
| `ssh-exploit` | 1531 |
| `redis-exploit` | 568 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 512 |
| `llamacpp-abuse` | 481 |
| `litellm-key-replay` | 457 |
| `ollama-abuse` | 307 |
| `php-nemesiis` | 203 |
| `iis-nemesiis` | 163 |
| `jupyter-abuse` | 107 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4695 |
| `mcp` | 1059 |
| `llamacpp` | 1001 |
| `litellm` | 768 |
| `docker` | 715 |
| `vllm` | 642 |
| `redis` | 591 |
| `ollama` | 580 |
| `php` | 423 |
| `jupyter` | 410 |
| `iis` | 330 |
| `hfhub` | 282 |
| `ray` | 175 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2587 |
| `admin` | 1311 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 551 |
| `ftpuser` | 354 |
| `guest` | 332 |
| `user` | 258 |
| `ftp` | 235 |
| `test` | 216 |
| `config` | 216 |
| `bin` | 200 |
| `george` | 198 |
| `1234` | 193 |
| `anton` | 193 |
| `installer` | 193 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1457 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 867 |
| `1234` | 780 |
| `admin` | 593 |
| `12345678` | 580 |
| `12345` | 503 |
| `1` | 397 |
| `P@ssw0rd` | 367 |
| `admin123` | 361 |
| `1111` | 242 |
| `admin@123` | 221 |
| `abc123` | 216 |
| `abcd1234` | 215 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1780 |
| `echo` | 1503 |
| `cat` | 1500 |
| `cd` | 1456 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1279 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1006 |
| `chat` | 513 |
| `container_create` | 481 |


_Generated from first-party honeypot capture. CC BY 4.0._
