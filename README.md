# SOC Investigation: Detecting Suspicious Windows Logins with Wazuh
Home lab using Wazuh to detect and investigate repeated failed Windows logins (Event IDs 4625 and 4624).

## Lab setup

| Part | What it does |
|---|---|
| VirtualBox | Runs the virtual machines |
| Wazuh server 4.14.8 | Collects and checks the logs |
| Windows 7 (`Alex-PC`) | The machine being monitored, with Wazuh agent 4.14.7 |

The virtual machines used a bridged network adapter.

## What I did

1. Installed the Wazuh agent on Windows 7 and connected it to the Wazuh server.
2. Turned on logging for successful and failed logins.
3. Entered wrong passwords many times for a test account called `Testing`, then logged in with the correct password.
4. Searched for these events in Wazuh and studied them.

## Incident report

### Summary
On 29 December 2026, Wazuh showed the alert **Multiple Windows Logon Failures** (rule 60204, level 10) on `Alex-PC`. After that, the `Testing` account logged in successfully. I did this test myself in my own lab.

### Timeline (time shown in Wazuh)

| Time | What happened |
|---|---|
| 15:00:40 | Failed login |
| 15:01:12 | Alert for multiple failed logins |
| 15:01:14 to 15:01:22 | More failed logins |
| 15:02:26 | Successful login to `Testing` |

A search of the last 24 hours showed 18 failed login events, including my earlier tries.

### Details from one failed login

| Field | Value | Meaning |
|---|---|---|
| Event ID | 4625 | Login failed |
| targetUserName | Testing | Account that was tried |
| logonType | 2 | Typed directly on the machine |
| ipAddress | 127.0.0.1 | Same machine, not another computer |
| subStatus | 0xc000006a | Username was correct, password was wrong |
| processName | winlogon.exe | Windows login screen |

### My analysis
Many failed logins followed by a successful one can mean someone was guessing the password (MITRE ATT&CK T1110.001). The event I checked shows the attempt was made on the machine itself. I saw no sign in it of an attack over the network.

### Result
**The detection worked. The activity was my own planned test.** In a real company, I would report it to a senior analyst unless the user confirmed it was them.

### What should be done in a real case
- Ask the account owner if they made these attempts.
- If they did not, change the password, inform the L2 team and check what the account did after logging in.
- Lock accounts after several wrong passwords and use strong passwords.
- Check who could physically use the machine.

## Screenshots

### Setup: Virtual machines
![Virtual machines in VirtualBox](Lab%20VMs.png)

### Setup: Wazuh agent connected
![Wazuh dashboard showing one active agent](Agent%20Active.png)

### Setup: Login logging turned on
![Audit logon events set to Success and Failure](Audit%20Policy.png)

### 1. Alert
![Multiple failed logins alert](Alert.png)

### 2. Failed logins
![List of failed logins](Failed%20Logins.png)

### 3. Event details
![Details of one failed login](Event%20Details.png)

### 4. Successful login
![Successful login for Testing](Success%20Login.png)

## Problems I solved
- The Wazuh manager service had failed, so the agent could not connect. I got the server running again.
- Failed logins were not showing until I checked the Windows logging setting.

## What I learned
- How to read Windows Event IDs 4624 (successful login) and 4625 (failed login).
- How Wazuh combines many failed logins into one important alert.
- How to make a timeline and write an investigation report.
