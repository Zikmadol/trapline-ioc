# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8999 attackers** · **2,075,647 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 559 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 540 |
| Stage-2 hosts named in payloads | 114 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15128 |
| `ssh-bruteforce` | 3022 |
| `ssh-exploit` | 1529 |
| `redis-exploit` | 565 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 510 |
| `llamacpp-abuse` | 481 |
| `litellm-key-replay` | 457 |
| `ollama-abuse` | 307 |
| `php-nemesiis` | 201 |
| `iis-nemesiis` | 163 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4681 |
| `mcp` | 1058 |
| `llamacpp` | 1000 |
| `litellm` | 766 |
| `docker` | 714 |
| `vllm` | 639 |
| `redis` | 588 |
| `ollama` | 580 |
| `php` | 421 |
| `jupyter` | 409 |
| `iis` | 330 |
| `hfhub` | 282 |
| `ray` | 175 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2585 |
| `admin` | 1311 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 532 |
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
| `uname` | 1777 |
| `echo` | 1500 |
| `cat` | 1497 |
| `cd` | 1455 |
| `crontab` | 1379 |
| `lscpu` | 1372 |
| `ls` | 1278 |
| `free` | 1242 |
| `whoami` | 1237 |
| `df` | 1235 |
| `top` | 1233 |
| `w` | 1232 |
| `canary_env` | 1004 |
| `chat` | 513 |
| `container_create` | 479 |


_Generated from first-party honeypot capture. CC BY 4.0._
