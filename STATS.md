# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7115 attackers** · **1,474,593 hostile actions** · covering 81 day(s) through 2026-12-02

| signal | count |
|---|---|
| GPU / AI-hardware probing | 375 |
| Used a planted canary credential | 327 |
| Seen on more than one sensor | 570 |
| Stage-2 hosts named in payloads | 80 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 13719 |
| `ssh-bruteforce` | 2154 |
| `ssh-exploit` | 1507 |
| `redis-exploit` | 1402 |
| `mcp-abuse` | 399 |
| `llamacpp-abuse` | 296 |
| `litellm-key-replay` | 280 |
| `docker-abuse` | 258 |
| `ollama-abuse` | 183 |
| `jupyter-abuse` | 65 |
| `litellm-abuse` | 40 |
| `vllm-abuse` | 39 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 3844 |
| `redis` | 1438 |
| `mcp` | 836 |
| `llamacpp` | 742 |
| `vllm` | 548 |
| `litellm` | 526 |
| `docker` | 430 |
| `jupyter` | 373 |
| `ollama` | 337 |
| `hfhub` | 293 |
| `php` | 234 |
| `ray` | 90 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2130 |
| `345gs5662d34` | 1109 |
| `admin` | 997 |
| `ubuntu` | 443 |
| `guest` | 255 |
| `ftpuser` | 253 |
| `user` | 230 |
| `test` | 180 |
| `ftp` | 164 |
| `config` | 149 |
| `deploy` | 134 |
| `george` | 132 |
| `bin` | 131 |
| `git` | 129 |
| `1234` | 128 |

### Top passwords tried

| password | tries |
|---|---|
| `345gs5662d34` | 1103 |
| `123456` | 1100 |
| `3245gs5662d34` | 1097 |
| `123` | 672 |
| `1234` | 564 |
| `admin` | 446 |
| `12345678` | 431 |
| `12345` | 378 |
| `1` | 310 |
| `admin123` | 277 |
| `P@ssw0rd` | 267 |
| `password` | 180 |
| `1111` | 168 |
| `123456789` | 161 |
| `admin@123` | 155 |

### Top commands run

| command | times |
|---|---|
| `uname` | 1662 |
| `cd` | 1437 |
| `cat` | 1427 |
| `echo` | 1411 |
| `crontab` | 1356 |
| `lscpu` | 1348 |
| `ls` | 1237 |
| `free` | 1231 |
| `whoami` | 1229 |
| `df` | 1227 |
| `w` | 1226 |
| `top` | 1225 |
| `INFO` | 1038 |
| `PING` | 851 |
| `canary_env` | 709 |


_Generated from first-party honeypot capture. CC BY 4.0._
