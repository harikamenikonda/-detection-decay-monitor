# Detection Decay Monitor

**A security alert that stops working doesn't tell you. This tool does.**

Detection Decay Monitor safely simulates suspicious activity in a Wazuh SIEM lab, checks that the right alert fires, measures how long it takes, and shows the health of every detection on a dashboard.

![Detection Decay Monitor dashboard](screenshots/dashboard.png)

## The problem

Detection rules can stop working after an update, a configuration change, or a broken log source. Nothing looks wrong, because a broken rule and a quiet network look the same: no alerts. This is called **detection decay**.

This project tests detections on purpose, so a silent failure shows up as a red mark instead of going unnoticed.

## How it works

```mermaid
flowchart LR
    A[ddm.py runs a safe test] --> B[Linux logs the activity]
    B --> C[Wazuh checks its rules]
    C --> D{Expected rule fired?}
    D -->|Yes| E[Record FIRED and seconds]
    D -->|No| F[Record a failed check]
    E --> G[(ddm_history.csv)]
    F --> G
    G --> H[make_dashboard.py]
    H --> I[dashboard.html]
```

## Detections tested

| Test | Wazuh rule | Rule type | MITRE ATT&CK |
|---|---|---|---|
| Sudo to root | 5402 | Built-in | [T1548.003](https://attack.mitre.org/techniques/T1548/003/) Sudo and Sudo Caching |
| New user created | 5902 | Built-in | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) Local Account |
| Fake SSH login | 5710 | Built-in | [T1110](https://attack.mitre.org/techniques/T1110/) Brute Force |
| Password file access | 100201 | Custom | [T1003.008](https://attack.mitre.org/techniques/T1003/008/) /etc/passwd and /etc/shadow |
| Download as root | 100202 | Custom | [T1105](https://attack.mitre.org/techniques/T1105/) Ingress Tool Transfer |

The two custom rules are in [`local_rules.xml`](local_rules.xml). Both build on Wazuh's built-in rule 5402, so they are only checked after a command runs as root through sudo.

## Results

Results from 5 test runs on December 26, 2026:

| Test | Checks passed | Average time to alert |
|---|---|---|
| Sudo to root | 5 of 5 | 2.3 s |
| New user created | 5 of 5 | 2.2 s |
| Fake SSH login | 5 of 5 | 2.0 s |
| Password file access | 4 of 5 | 2.1 s |
| Download as root | 5 of 5 | 2.3 s |

**24 of 25 checks passed.** The monitor recorded one failed check, for Password file access. The next run showed the same rule working again.

## Project files

| File | Purpose |
|---|---|
| `ddm.py` | Runs the tests and records the results |
| `make_dashboard.py` | Turns the results into an HTML dashboard |
| `local_rules.xml` | The two custom Wazuh rules |
| `ddm_history.csv` | Results from past runs |
| `dashboard.html` | Example dashboard |
| `screenshots/` | Images of the project |

## Run it yourself

> **Warning:** Use this only in a lab you own. The tests run commands as root and imitate attacker activity.

**You need:** a Wazuh server (built on the 4.14.12 OVA), Python 3, and sudo access. `make_dashboard.py` uses only the Python standard library.

**1. Add the custom rules**

Paste the contents of `local_rules.xml` at the bottom of `/var/ossec/etc/rules/local_rules.xml` on the Wazuh server. Then check the rules and restart Wazuh:

```bash
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

**2. Run the tests**

```bash
python3 ddm.py
```

**3. Build and open the dashboard**

```bash
python3 make_dashboard.py
python3 -m http.server 8000 -d report
```

Open `http://<server-ip>:8000/dashboard.html`. Press `Ctrl+C` to stop the web server when you are done.

## Reading the dashboard

- **HEALTHY:** the rule fired in the latest run
- **DECAYED:** the rule did not fire in the latest run
- **History:** one bar per run, oldest to newest. Green means it fired, red means it did not.

If a detection shows DECAYED, check these in order:

1. Is the Wazuh manager running?
2. Did the activity reach the logs?
3. Is the rule still present and enabled?
4. Did a recent update or rule change affect it?

## Limitations

- It covers 5 detections on a single Linux server.
- It shows that a rule fires for one known test, not for every version of an attack.
- It does not measure false positives.

## Ideas for next steps

- Send a notification when a detection decays
- Add Windows detections using Sysmon
- Run the tests automatically after every rule change

## What I learned

- Having a rule is not the same as having a working detection.
- How to write custom Wazuh rules using parent rules and PCRE2 patterns.
- How to map detections to MITRE ATT&CK.
- How to connect to a virtual lab using SSH, SCP, and NAT port forwarding.

## Author

**Harika Menikonda**
