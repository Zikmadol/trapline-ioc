# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7457 attackers** · **1,921,855 hostile actions** · covering 101 day(s) through 2026-12-22

| signal | count |
|---|---|
| GPU / AI-hardware probing | 431 |
| Used a planted canary credential | 564 |
| Seen on more than one sensor | 409 |
| Stage-2 hosts named in payloads | 90 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14757 |
| `ssh-bruteforce` | 2529 |
| `ssh-exploit` | 1541 |
| `mcp-abuse` | 490 |
| `llamacpp-abuse` | 432 |
| `litellm-key-replay` | 383 |
| `docker-abuse` | 360 |
| `redis-exploit` | 310 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 97 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4156 |
| `mcp` | 944 |
| `llamacpp` | 839 |
| `litellm` | 613 |
| `vllm` | 525 |
| `docker` | 493 |
| `ollama` | 477 |
| `redis` | 328 |
| `jupyter` | 311 |
| `php` | 242 |
| `hfhub` | 208 |
| `ray` | 145 |
| `iis` | 104 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2312 |
| `345gs5662d34` | 1109 |
| `admin` | 1105 |
| `ubuntu` | 470 |
| `guest` | 301 |
| `ftpuser` | 297 |
| `user` | 236 |
| `ftp` | 209 |
| `config` | 193 |
| `test` | 180 |
| `george` | 173 |
| `bin` | 172 |
| `1234` | 170 |
| `anton` | 169 |
| `installer` | 169 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1190 |
| `345gs5662d34` | 1101 |
| `3245gs5662d34` | 1096 |
| `123` | 703 |
| `1234` | 613 |
| `admin` | 537 |
| `12345678` | 478 |
| `12345` | 428 |
| `admin123` | 328 |
| `1` | 325 |
| `P@ssw0rd` | 309 |
| `1111` | 212 |
| `admin@123` | 197 |
| `abc123` | 193 |
| `abcd1234` | 193 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1719 |
| `cat` | 1456 |
| `echo` | 1450 |
| `cd` | 1446 |
| `crontab` | 1370 |
| `lscpu` | 1363 |
| `ls` | 1257 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 920 |
| `chat` | 419 |
| `container_create` | 319 |


_Generated from first-party honeypot capture. CC BY 4.0._
