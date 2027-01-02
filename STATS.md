# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**9059 attackers** · **2,078,473 hostile actions** · covering 112 day(s) through 2027-01-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 563 |
| Used a planted canary credential | 701 |
| Seen on more than one sensor | 543 |
| Stage-2 hosts named in payloads | 115 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15144 |
| `ssh-bruteforce` | 3049 |
| `ssh-exploit` | 1532 |
| `redis-exploit` | 578 |
| `mcp-abuse` | 516 |
| `docker-abuse` | 512 |
| `llamacpp-abuse` | 481 |
| `litellm-key-replay` | 459 |
| `ollama-abuse` | 308 |
| `php-nemesiis` | 204 |
| `iis-nemesiis` | 164 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4713 |
| `mcp` | 1062 |
| `llamacpp` | 1002 |
| `litellm` | 771 |
| `docker` | 717 |
| `vllm` | 644 |
| `redis` | 601 |
| `ollama` | 583 |
| `php` | 426 |
| `jupyter` | 412 |
| `iis` | 333 |
| `hfhub` | 285 |
| `ray` | 176 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2589 |
| `admin` | 1312 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 575 |
| `ftpuser` | 355 |
| `guest` | 333 |
| `user` | 258 |
| `ftp` | 236 |
| `config` | 217 |
| `test` | 216 |
| `bin` | 201 |
| `george` | 199 |
| `1234` | 194 |
| `anton` | 194 |
| `installer` | 194 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1458 |
| `345gs5662d34` | 1092 |
| `3245gs5662d34` | 1090 |
| `123` | 867 |
| `1234` | 782 |
| `admin` | 593 |
| `12345678` | 581 |
| `12345` | 504 |
| `1` | 397 |
| `P@ssw0rd` | 368 |
| `admin123` | 362 |
| `1111` | 243 |
| `admin@123` | 222 |
| `abc123` | 217 |
| `abcd1234` | 216 |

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
| `canary_env` | 1007 |
| `chat` | 514 |
| `container_create` | 483 |


_Generated from first-party honeypot capture. CC BY 4.0._
