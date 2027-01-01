# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**8979 attackers** · **2,075,312 hostile actions** · covering 111 day(s) through 2027-01-01

| signal | count |
|---|---|
| GPU / AI-hardware probing | 558 |
| Used a planted canary credential | 696 |
| Seen on more than one sensor | 538 |
| Stage-2 hosts named in payloads | 113 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 15123 |
| `ssh-bruteforce` | 3012 |
| `ssh-exploit` | 1530 |
| `redis-exploit` | 559 |
| `mcp-abuse` | 514 |
| `docker-abuse` | 509 |
| `llamacpp-abuse` | 481 |
| `litellm-key-replay` | 457 |
| `ollama-abuse` | 306 |
| `php-nemesiis` | 200 |
| `iis-nemesiis` | 163 |
| `jupyter-abuse` | 106 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4671 |
| `mcp` | 1058 |
| `llamacpp` | 1000 |
| `litellm` | 766 |
| `docker` | 712 |
| `vllm` | 638 |
| `redis` | 582 |
| `ollama` | 579 |
| `php` | 419 |
| `jupyter` | 409 |
| `iis` | 329 |
| `hfhub` | 282 |
| `ray` | 175 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2585 |
| `admin` | 1310 |
| `345gs5662d34` | 1112 |
| `ubuntu` | 522 |
| `ftpuser` | 353 |
| `guest` | 332 |
| `user` | 258 |
| `ftp` | 235 |
| `config` | 216 |
| `test` | 215 |
| `bin` | 199 |
| `george` | 198 |
| `1234` | 193 |
| `anton` | 193 |
| `installer` | 193 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1456 |
| `345gs5662d34` | 1093 |
| `3245gs5662d34` | 1090 |
| `123` | 866 |
| `1234` | 779 |
| `admin` | 592 |
| `12345678` | 580 |
| `12345` | 502 |
| `1` | 396 |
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
| `canary_env` | 1003 |
| `chat` | 513 |
| `container_create` | 477 |


_Generated from first-party honeypot capture. CC BY 4.0._
