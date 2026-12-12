## Week 4: Brute-Force Attack and Detection

**What happened:** I wanted to test the SIEM when faced with a possible brute force attack. Before I could do that I had to enable port 3389 on the Windows VM so I could start attacking. After that I used THC-Hydra from the Kali Linux machine to test it, simulating the attack by having `passwords.txt` contain 9 incorrect passwords and one correct password, to see what would happen.

**When:** [fill in your date]

**How I know (the evidence trail):** I found an evidence trail from Wazuh with these alerts, in order:

1. 7× rule 60122, "Logon Failure - Unknown user or bad password"
2. 1× rule 60204, "Multiple Windows logon failures" (a correlation alert, meaning Wazuh noticed the pattern of repeated failures, not just one event on its own)
3. 2× rule 67028, "Special privileges assigned to new logon"
4. 1× rule 92657, "Successful Remote Logon Detected," targeting `labuser` from IP 10.10.10.10, the same source IP as the failed attempts

One alert also flagged a "possible pass-the-hash" attempt based on NTLM authentication. I investigated this rather than taking it at face value: my lab VMs are in a workgroup with no domain controller, so Windows has no Kerberos available and falls back to NTLM for any network logon, including a normal RDP login with a typed password. NTLM traffic looks the same whether a real password was used or a stolen hash was replayed, so the rule can only say "possible," not confirmed. Since Hydra was supplying real, plaintext password guesses from a wordlist, this was password guessing (Brute Force), not an actual pass-the-hash attack.

**How serious this is:** In the SIEM, you can see how serious an attack is when an alert shows an admin or RDP account logging in right after a series of failed login attempts. That pattern is what makes a successful logon suspicious, not the logon by itself. In my case, `labuser` logged in successfully from the same IP that had just generated 7 failed attempts, which is the signature of a successful brute-force attempt rather than an unrelated login.

**MITRE ATT&CK mapping:**

| Technique | Name | Why it applies |
|---|---|---|
| T1110 | Brute Force | The repeated password guesses against one account |
| T1021.001 | Remote Desktop Protocol | RDP was the access vector used |
| T1078 | Valid Accounts | Once the correct password was found, the attacker had legitimate, working credentials |

Wazuh's own rule also tagged this event with T1550.002 (Pass the Hash). I'm not including that one, since it doesn't match what actually happened, a real password was used, not a stolen hash, and I believe this tag was a false positive caused by NTLM authentication being normal in a workgroup environment.

**What I'd do next:** I would lock the `labuser` account and reset its password. In a real SOC, if I were Tier 1, I likely wouldn't have permission to lock an admin account myself, so I'd escalate to Tier 2. I'd also block the source IP the attack came from, even though IP addresses are low on the Pyramid of Pain and easy for an attacker to change, blocking it still disrupts the attack for the time being and raises the cost of continuing. Longer term, I'd flag that RDP should be restricted so only trusted internal sources can reach it at all, rather than being open to any machine on the network, since that's what let the attack reach the account in the first place.

**Proof:**

![Hydra attack output showing a valid password found](../images/hydra-attack.png)
*THC-Hydra output from Kali, showing the completed run and the one valid password found.*

![Sequence of alerts in Wazuh for the attack](../images/wazuh-alert-sequence.png)
*Wazuh Threat Hunting view showing the failed logons, the correlation alert, and the successful logon in sequence.*

![Successful RDP logon event showing source and destination IPs](../images/wazuh-successful-logon-ip.png)
*Successful remote logon event (92657), showing the attacker's source IP (10.10.10.10) and the target (10.10.10.20).*

![Possible pass-the-hash alert investigated as a false positive](../images/wazuh-pass-the-hash.png)
*The "possible pass-the-hash" alert triggered by NTLM authentication, which I determined was a false positive caused by the lab's workgroup setup rather than an actual pass-the-hash attack.*

![Possible pass-the-hash alert investigated as a false positive](images/wazuh-pass-the-hash.png)
*The "possible pass-the-hash" alert triggered by NTLM authentication, which I determined was a false positive caused by the lab's workgroup setup rather than an actual pass-the-hash attack.*
