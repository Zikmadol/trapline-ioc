# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**6781 attackers** · **1,875,117 hostile actions** · covering 95 day(s) through 2026-12-16

| signal | count |
|---|---|
| GPU / AI-hardware probing | 414 |
| Used a planted canary credential | 465 |
| Seen on more than one sensor | 345 |
| Stage-2 hosts named in payloads | 64 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14548 |
| `ssh-bruteforce` | 2414 |
| `ssh-exploit` | 1541 |
| `mcp-abuse` | 463 |
| `llamacpp-abuse` | 402 |
| `litellm-key-replay` | 353 |
| `docker-abuse` | 328 |
| `ollama-abuse` | 230 |
| `redis-exploit` | 204 |
| `jupyter-abuse` | 77 |
| `litellm-abuse` | 56 |
| `vllm-abuse` | 51 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4011 |
| `mcp` | 852 |
| `llamacpp` | 726 |
| `litellm` | 534 |
| `vllm` | 446 |
| `docker` | 429 |
| `ollama` | 355 |
| `jupyter` | 247 |
| `redis` | 216 |
| `hfhub` | 163 |
| `php` | 150 |
| `ray` | 105 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2217 |
| `345gs5662d34` | 1109 |
| `admin` | 1063 |
| `ubuntu` | 467 |
| `guest` | 287 |
| `ftpuser` | 283 |
| `user` | 234 |
| `ftp` | 194 |
| `test` | 181 |
| `config` | 179 |
| `george` | 159 |
| `bin` | 158 |
| `1234` | 156 |
| `anton` | 155 |
| `installer` | 155 |

### Top passwords tried

| password | tries |
|---|---|
| `123456` | 1166 |
| `345gs5662d34` | 1103 |
| `3245gs5662d34` | 1097 |
| `123` | 702 |
| `1234` | 597 |
| `admin` | 505 |
| `12345678` | 460 |
| `12345` | 414 |
| `1` | 322 |
| `admin123` | 313 |
| `P@ssw0rd` | 298 |
| `1111` | 196 |
| `password` | 184 |
| `admin@123` | 183 |
| `abcd1234` | 179 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1703 |
| `cat` | 1447 |
| `cd` | 1445 |
| `echo` | 1435 |
| `crontab` | 1366 |
| `lscpu` | 1359 |
| `ls` | 1251 |
| `free` | 1233 |
| `whoami` | 1231 |
| `df` | 1228 |
| `w` | 1226 |
| `top` | 1225 |
| `canary_env` | 868 |
| `chat` | 326 |
| `container_create` | 283 |


_Generated from first-party honeypot capture. CC BY 4.0._
