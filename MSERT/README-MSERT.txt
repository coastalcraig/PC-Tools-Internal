Microsoft Safety Scanner (MSERT) – Usage & Log Location
======================================================

Purpose
-------
Microsoft Safety Scanner (MSERT) is used as the standard, on-demand malware
verification tool. It is a standalone Microsoft product that runs reliably
and produces a verifiable log after each scan.

This tool is used for:
- Post-build security verification
- Client reassurance
- Second-opinion malware scanning
- Situations where Defender UI or PowerShell scanning is unreliable

IMPORTANT:
---------
MSERT expires approximately every 10 days.
Always download the latest version from Microsoft before running.

Official download page:
https://learn.microsoft.com/windows/security/threat-protection/intelligence/safety-scanner

How to Use
----------
1. Open the MSERT shortcut or download page
2. Download the latest MSERT executable
3. Run MSERT as Administrator
4. Accept the license agreement
5. Select "Full Scan"
6. Allow the scan to complete

Log File Location
-----------------
After the scan completes, the results are written to:

C:\Windows\debug\msert.log

This log includes:
- Scan start and completion time
- Scan type
- Files scanned
- Detection results (if any)
- Actions taken

Verification Standard
---------------------
If:
- MSERT Full Scan completes successfully
- AND msert.log shows no infections found

Then:
- The system is considered clean and accepted.

Notes
-----
- MSERT does not remain installed after use
- MSERT does not provide real-time protection
- Microsoft Defender remains enabled for ongoing protection
- MSERT is used strictly for verification and confirmation
