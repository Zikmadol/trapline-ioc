# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7586 attackers** · **6,528,842 hostile actions** · covering 90 day(s) through 2026-12-11

| signal | count |
|---|---|
| GPU / AI-hardware probing | 404 |
| Used a planted canary credential | 405 |
| Seen on more than one sensor | 502 |
| Stage-2 hosts named in payloads | 92 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14226 |
| `ssh-bruteforce` | 2353 |
| `ssh-exploit` | 1529 |
| `redis-exploit` | 1334 |
| `mcp-abuse` | 424 |
| `llamacpp-abuse` | 372 |
| `litellm-key-replay` | 335 |
| `docker-abuse` | 295 |
| `ollama-abuse` | 209 |
| `jupyter-abuse` | 73 |
| `litellm-abuse` | 50 |
| `vllm-abuse` | 48 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4029 |
| `redis` | 1377 |
| `mcp` | 921 |
| `llamacpp` | 838 |
| `litellm` | 622 |
| `vllm` | 566 |
| `docker` | 449 |
| `jupyter` | 393 |
| `ollama` | 362 |
| `hfhub` | 282 |
| `php` | 173 |
| `ray` | 110 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2184 |
| `345gs5662d34` | 1109 |
| `admin` | 1042 |
| `ubuntu` | 460 |
| `guest` | 274 |
| `ftpuser` | 271 |
| `user` | 231 |
| `ftp` | 182 |
| `test` | 180 |
| `config` | 166 |
| `george` | 148 |
| `bin` | 147 |
| `1234` | 145 |
| `anton` | 144 |
| `installer` | 144 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1146 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 696 |
| `1234` | 583 |
| `admin` | 483 |
| `12345678` | 449 |
| `12345` | 401 |
| `1` | 317 |
| `admin123` | 299 |
| `P@ssw0rd` | 286 |
| `password` | 184 |
| `1111` | 184 |
| `admin@123` | 171 |
| `abcd1234` | 167 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1694 |
| `cd` | 1443 |
| `cat` | 1440 |
| `echo` | 1428 |
| `crontab` | 1365 |
| `lscpu` | 1357 |
| `ls` | 1243 |
| `free` | 1232 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 933 |
| `canary_env` | 822 |
| `PING` | 801 |


_Generated from first-party honeypot capture. CC BY 4.0._
