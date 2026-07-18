# Python Honeypot

A simple, educational honeypot with three fake services -- SSH, FTP, and an
HTTP login page -- that look real enough to attract scanners and bots, but
implement zero real functionality. Every connection attempt, command, and
login attempt is logged in structured JSON so you can analyze attacker
behavior afterward.

## How it works

```
Attacker connects --> fake service sends a realistic banner/page
                  --> whatever the attacker sends (commands, credentials) is captured
                  --> logger.py records it as a JSON line (timestamp, service, IP, details)
                  --> service replies with a generic failure and disconnects
```

No real authentication, file access, or command execution ever happens --
these services exist purely to look interesting and record activity.

## Project structure

```
honeypot/
  main.py                  # starts all enabled fake services in threads
  logger.py                 # structured JSONL event logger
  config.json                # which services/ports are enabled
  services/
    ssh_honeypot.py          # fake SSH banner + capture handshake bytes
    ftp_honeypot.py           # fake FTP server, captures USER/PASS attempts
    http_honeypot.py          # fake "Employee Portal" login page
```

## Setup

Requires Python 3.9+, no external dependencies -- everything uses the
standard library (`socket`, `http.server`, `threading`).

## Configuring

Edit `config.json`:

```json
{
  "services": {
    "ssh":  {"enabled": true, "port": 2222, "banner": "SSH-2.0-OpenSSH_7.4"},
    "ftp":  {"enabled": true, "port": 2121, "banner": "220 (vsFTPd 3.0.3)"},
    "http": {"enabled": true, "port": 8080, "fake_page_title": "Employee Portal Login"}
  },
  "log_file": "honeypot.log",
  "bind_host": "0.0.0.0"
}
```

- Toggle any service off with `"enabled": false`.
- Ports default to non-privileged numbers (2222, 2121, 8080) so you don't need root to run it. You *can* set them to the real well-known ports (22, 21, 80) to look more convincing to scanners, but that requires root/admin and means the real service can't also run on that port.
- Set `bind_host` to `127.0.0.1` while testing locally so nothing outside your machine can reach it.

## Running it

```bash
python3 main.py
```

or with a custom config:

```bash
python3 main.py --config myconfig.json
```

Stop anytime with `Ctrl+C`.

## Testing it yourself

While it's running, try connecting like an "attacker" would, from another terminal:

```bash
# SSH honeypot
nc 127.0.0.1 2222

# FTP honeypot
nc 127.0.0.1 2121
# then type: USER admin  [Enter]  PASS hunter2  [Enter]

# HTTP honeypot
curl http://127.0.0.1:8080/admin
curl -X POST http://127.0.0.1:8080/login -d "username=admin&password=test123"
```

Watch `honeypot.log` fill up with structured events like:

```json
{"timestamp": "2026-07-18T09:56:58Z", "service": "ftp", "src_ip": "127.0.0.1", "src_port": 53644, "event_type": "login_attempt", "details": {"username": "admin", "password": "hunter2"}}
```

## Analyzing captured data

Since logs are JSONL, you can quickly load them for analysis:

```python
import json
import pandas as pd

events = [json.loads(line) for line in open("honeypot.log")]
df = pd.DataFrame(events)
print(df["service"].value_counts())          # which fake service got hit most
print(df[df.event_type == "login_attempt"])   # every credential guess made
```

## Extending this project

1. **More fake services** -- add Telnet, SMTP, or a fake Redis/MySQL banner following the same pattern as `ssh_honeypot.py`.
2. **GeoIP + alerting** -- look up attacker IPs (e.g. with a GeoIP database) and send a Slack/email alert on the first hit from a new IP.
3. **Fingerprint deduplication** -- track repeat attackers and flag known credential-stuffing password lists.
4. **Dashboard** -- build a small Flask/Streamlit dashboard that reads `honeypot.log` and shows live charts of attack volume by service/IP/time.
5. **Deploy on a cloud VM** -- put it on a small VPS with a public IP to see real internet scanning traffic (see legal/ethical notes below first).

## ⚠️ Legal & ethical notes

- **Only deploy this on infrastructure you own or have explicit permission to run it on.** Running honeypots on networks you don't control, or without informing your institution/employer, can violate policy or law depending on jurisdiction.
- Never bind this to a port also used by a *real* service you care about protecting -- doing so could create confusion or a false sense of security.
- This is a **low-interaction honeypot** -- it captures connection attempts and credentials, but never executes anything an attacker sends and never stores real data. It's designed to be safe to run, but don't expose it as a substitute for actually securing real systems.
- If you deploy it on a public cloud VM for a class project, check your provider's and institution's acceptable use policies first -- some cloud providers restrict honeypot/deception traffic.
