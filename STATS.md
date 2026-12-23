# What the attackers did — recent activity

Aggregate, sanitised view of **recent** activity against the Trapline honeypot sensors (the capture window below) — no raw logs, no credentials of ours, no prompts. The IP feed itself (`ips.txt`) is cumulative; these counts are the rolling window.

**7591 attackers** · **1,930,433 hostile actions** · covering 102 day(s) through 2026-12-23

| signal | count |
|---|---|
| GPU / AI-hardware probing | 450 |
| Used a planted canary credential | 587 |
| Seen on more than one sensor | 417 |
| Stage-2 hosts named in payloads | 91 |

### By category

| category | IPs |
|---|---|
| `canary-aws-key` | 14788 |
| `ssh-bruteforce` | 2570 |
| `ssh-exploit` | 1550 |
| `mcp-abuse` | 491 |
| `llamacpp-abuse` | 435 |
| `litellm-key-replay` | 389 |
| `docker-abuse` | 380 |
| `redis-exploit` | 325 |
| `ollama-abuse` | 256 |
| `php-nemesiis` | 104 |
| `jupyter-abuse` | 88 |
| `ollama-key-replay` | 75 |

### By protocol

| protocol | events |
|---|---|
| `ssh` | 4214 |
| `mcp` | 952 |
| `llamacpp` | 849 |
| `litellm` | 623 |
| `vllm` | 534 |
| `docker` | 519 |
| `ollama` | 480 |
| `redis` | 343 |
| `jupyter` | 314 |
| `php` | 257 |
| `hfhub` | 210 |
| `ray` | 146 |
| `iis` | 117 |

### Top usernames tried

| username | tries |
|---|---|
| `root` | 2357 |
| `admin` | 1110 |
| `345gs5662d34` | 1110 |
| `ubuntu` | 472 |
| `guest` | 304 |
| `ftpuser` | 299 |
| `user` | 237 |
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
| `123456` | 1219 |
| `345gs5662d34` | 1102 |
| `3245gs5662d34` | 1095 |
| `123` | 725 |
| `1234` | 640 |
| `admin` | 541 |
| `12345678` | 507 |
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
| `uname` | 1727 |
| `cat` | 1463 |
| `echo` | 1457 |
| `cd` | 1447 |
| `crontab` | 1371 |
| `lscpu` | 1364 |
| `ls` | 1260 |
| `free` | 1234 |
| `whoami` | 1232 |
| `df` | 1229 |
| `w` | 1227 |
| `top` | 1226 |
| `canary_env` | 927 |
| `chat` | 423 |
| `container_create` | 339 |


_Generated from first-party honeypot capture. CC BY 4.0._
