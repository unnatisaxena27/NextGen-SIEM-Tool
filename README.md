NextGen-SIEM

A browser-based SIEM starter built in HTML, CSS and JavaScript. It is a learning project and prototype, not a replacement for a production SIEM.

Features
Intel agent: checks source IPs against a bad-IP list you paste in
Detection agent: matches log lines against rules mapped to MITRE ATT&CK
Learning agent: flags first-seen users and source IPs on a host, after 200 events
Response agent: groups alerts by source or host, scores risk and recommends an action
Analyst feedback: Confirm and False alarm adjust the scores of future alerts
Detections

Brute force, encoded PowerShell, credential dumping, shadow copy deletion, log clearing, web attacks, new admin users and known bad IPs.

Usage
Open nextgen-siem.html in a modern browser. No installation or server is needed.
Click Load sample attack, then Analyze logs.
To use your own data, paste one event per line:
host user source-IP message

Use - for an unknown user or IP:

web01 root 203.0.113.7 Failed password for root
pc07 ravi - vssadmin delete shadows /all /quiet

A brute-force alert needs five failed logins from the same source on one host in a single analysis run.

Data and privacy

Alerts and learned activity are saved in your browser's local storage. The page sends your logs nowhere. Clear all data removes them.

Limitations
No live log collection or automatic threat-feed updates
No automatic blocking: recommended actions are carried out by you
No user accounts or multi-user support
Simple pattern rules can miss attacks and raise false alarms
