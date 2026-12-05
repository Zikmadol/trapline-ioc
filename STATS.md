# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7270 attackers** · **5,696,842 hostile actions** · covering 84 day(s) through 2026-12-05

| signal | count |
|---|---|
| GPU / AI-hardware probing | 380 |
| Used a planted canary credential | 346 |
| Seen on more than one sensor | 588 |
| Stage-2 hosts named in payloads | 81 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13781 |
| `ssh-bruteforce` | 2172 |
| `ssh-exploit` | 1512 |
| `redis-exploit` | 1433 |
| `mcp-abuse` | 406 |
| `llamacpp-abuse` | 326 |
| `litellm-key-replay` | 302 |
| `docker-abuse` | 264 |
| `ollama-abuse` | 193 |
| `jupyter-abuse` | 67 |
| `litellm-abuse` | 43 |
| `vllm-abuse` | 42 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3874 |
| `redis` | 1470 |
| `mcp` | 893 |
| `llamacpp` | 795 |
| `vllm` | 568 |
| `litellm` | 566 |
| `docker` | 443 |
| `jupyter` | 396 |
| `ollama` | 356 |
| `hfhub` | 308 |
| `php` | 239 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2143 |
| `345gs5662d34` | 1109 |
| `admin` | 1007 |
| `ubuntu` | 444 |
| `guest` | 259 |
| `ftpuser` | 259 |
| `user` | 231 |
| `test` | 181 |
| `ftp` | 169 |
| `config` | 153 |
| `deploy` | 136 |
| `george` | 136 |
| `bin` | 135 |
| `1234` | 132 |
| `anton` | 132 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1110 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 673 |
| `1234` | 569 |
| `admin` | 456 |
| `12345678` | 436 |
| `12345` | 384 |
| `1` | 313 |
| `admin123` | 282 |
| `P@ssw0rd` | 271 |
| `password` | 184 |
| `1111` | 172 |
| `123456789` | 162 |
| `admin@123` | 159 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1669 |
| `cd` | 1438 |
| `cat` | 1430 |
| `echo` | 1414 |
| `crontab` | 1358 |
| `lscpu` | 1350 |
| `ls` | 1238 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1056 |
| `PING` | 869 |
| `canary_env` | 751 |


_Generated from first-party honeypot capture. CC BY 4.0._
