# Windows Logon Events Cheat Sheet

My notes from the SOC home lab (Windows 11 target, Wazuh SIEM).

## Event 4625: Logon Failure - Unknown user or bad password

| Field | Detail |
|---|---|
| **Wazuh rule** | 60122 |
| **What it means** | A failed login attempt by itself does not signal malicious or suspicious activity. By itself it can be a misinput. If seen continuously, it can be a sign of brute force or other attacks. |
| **Read these first** | `data.win.eventdata.subjectUserName` (the user that requested access)<br>`data.win.eventdata.targetUserName` (which account the subject is trying to access)<br>`data.win.eventdata.logonType` (how the logon was attempted)<br>`data.win.eventdata.failureReason` (why it failed, 4625 only)<br>`data.win.eventdata.ipAddress` (where the attempt came from) |
| **Normal** | An occasional failure, like the wrong passwords I typed at the sign-in screen in my lab. |
| **Suspicious** | Many failures in a short time, or failures followed by a success. |

## Event 4624: Windows Workstation Logon Success

| Field | Detail |
|---|---|
| **Wazuh rule** | 60118 |
| **What it means** | A successful login attempt. Usually not harmful, but it can be suspicious if multiple failed login attempts happened before. |
| **Read these first** | `data.win.eventdata.subjectUserName` (the user that requested access)<br>`data.win.eventdata.targetUserName` (which account the subject is trying to access)<br>`data.win.eventdata.logonType`<br>`data.win.eventdata.ipAddress` |
| **Normal** | My own sign-in to the Windows VM in my lab. |
| **Suspicious** | A success right after multiple failed attempts for the same account. |
