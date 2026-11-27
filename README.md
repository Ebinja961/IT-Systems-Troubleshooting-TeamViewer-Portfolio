[README.md](https://github.com/user-attachments/files/35506618/README.md)
IT Systems Troubleshooting & TeamViewer Remote Support Portfolio

Portfolio owner: EBINJA FRED  
Focus: IT Help Desk • Windows Troubleshooting • Remote Technical Support  
Tools: Windows 10/11, PowerShell, Command Prompt, Event Viewer, Device Manager, Task Manager, Services, TeamViewer Remote / QuickSupport

> Portfolio status: Practical learning and lab portfolio. Only mark a task completed after you have performed it and captured your own evidence. The sample scenarios are practice exercises, not claims of paid employment or customer support work.

Project overview
This portfolio demonstrates a structured approach to diagnosing Windows desktop issues, documenting support work, and delivering remote assistance professionally using TeamViewer.

Support workflow
1. Receive the request and confirm the user's identity and authority.
2. Record symptoms, start time, impact, urgency, device and error messages.
3. Obtain permission before remote viewing or control.
4. Diagnose methodically, starting with low-risk checks.
5. Explain proposed actions and obtain approval before making changes.
6. Apply an appropriate fix, verify the result with the user, and document it.
7. End the remote session securely and provide a resolution summary.

Skills demonstrated
- Windows operating-system troubleshooting and basic administration.
- Network diagnosis using 'ipconfig`, `ping`, `nslookup`, `tracert` and `netstat`.
- System diagnostics using Task Manager, Event Viewer, Device Manager and Services.
- PowerShell system information and diagnostic collection.
- Safe use of System File Checker (SFC) and DISM repair tools.
- Remote support workflow using TeamViewer Remote and QuickSupport.
- User communication, ticket notes, consent, escalation and closure.


TeamViewer remote-support approach
For one-time support, use an attended session so the user can see and approve the connection. TeamViewer's current workflow allows the supporter to create a session and share a session link or code; the end user joins and explicitly allows access. QuickSupport can be used by the end user to join without installing the full client.

- Official download: https://www.teamviewer.com/download/
- TeamViewer QuickSupport: https://www.teamviewer.com/en/solutions/use-cases/quicksupport/
- Attended support guide: https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-remote/remote-control/provide-attended-remote-support/

Do not request or publish a user's TeamViewer ID, password, session code, access token or private connection link in this public repository. Do not enable unattended access unless explicitly approved, configured under organisational policy and protected by appropriate account/device controls.

PowerShell tools
 Script                                              Purpose                                                              Changes system? 

 `Get-SystemHealth.ps1`                       Displays OS, disk, memory, uptime and network information                         No 
 `Collect-TroubleshootingBundle.ps1`         Saves diagnostic text files locally                                   Creates report files only  
 `Repair-WindowsImageAndFiles.ps1`            Runs DISM and SFC after confirmation                                  Yes; repair operations 

Read each script before running it. Use an elevated PowerShell window where required. Do not run repair commands on a managed production computer without approval and a maintenance plan.

 Practical case studies
The case studies in `docs/04-case-studies.md` are structured practice scenarios. They demonstrate a diagnostic approach without pretending simulated incidents were real customer tickets.

Evidence gallery
All screenshots below were captured by the portfolio owner on their own Windows device (27 Nov 2026). Personal information such as account names, security identifiers, computer names, session links and session codes has been redacted before publishing.

Evidence status
|  | Evidence | Status |
|---|---|---|
| 01 | Task Manager – Processes view | ✅ Completed |
| 02 | Task Manager – Performance / Memory | ✅ Completed |
| 03 | `ipconfig` adapter configuration | ✅ Completed |
| 04 | `nslookup` DNS test | ✅ Completed |
| 05 | Event Viewer – event details | ✅ Completed |
| 06 | TeamViewer – attended session created | ✅ Completed (redacted) |
| 07 | TeamViewer – consent/join screen and active test session | 🔲 Planned exercise |
| 08 | PowerShell health report (`Get-SystemHealth.ps1`) | 🔲 Planned exercise |
| 09 | Completed sample ticket (fictional details) | 🔲 Planned exercise |

 1. Task Manager – Processes
`evidence/01-task-manager-processes.png` — Task Manager showing per-process CPU, disk and network usage, with overall CPU at 97%.

![Task Manager processes view](evidence/01-task-manager-processes.png)

 2. Task Manager – Performance and memory
`evidence/02-task-manager-performance.png` — Performance tab showing CPU, memory (5.4 GB of 5.9 GB in use), disk, network adapters and GPU.

![Task Manager performance and memory view](evidence/02-task-manager-performance.png)

 3. Network adapter configuration
`evidence/03-ipconfig-adapters.png` — `ipconfig` output listing the network adapters and their connection state.

![ipconfig adapter output](evidence/03-ipconfig-adapters.png)

 4. DNS test
`evidence/04-dns-test.png` — remaining `ipconfig` output for the Wi-Fi adapter, followed by `nslookup` DNS testing.

![nslookup DNS test](evidence/04-dns-test.png)

 5. Event Viewer
`evidence/05-event-viewer.png` — Administrative Events custom view with a DistributedCOM warning (Event ID 10016) open in the General tab. Username, SID and computer name are redacted.

![Event Viewer showing DistributedCOM event 10016](evidence/05-event-viewer.png)

6. TeamViewer – attended session created
`evidence/06-teamviewer-session-created-redacted.png` — TeamViewer Remote Support "New session" dialog on the supporter's device. The session link, session code and profile image are redacted.

![TeamViewer session creation dialog, redacted](evidence/06-teamviewer-session-created-redacted.png)

 Planned evidence (not yet performed)
These items are planned exercises. Screenshots will be added only after the tasks are performed and evidence is captured.

- `evidence/07-teamviewer-consent.png` — attended-session consent/join screen using own test devices; hide IDs and codes.
- `evidence/07-teamviewer-session-redacted.png` — authorised test session; hide partner ID, session code and private content.
- `evidence/08-powershell-health-report.png` — output from the included diagnostic script.
- `evidence/09-ticket-resolution.png` — completed sample ticket using fictional details.


How to use this portfolio
1. Read `docs/01-troubleshooting-methodology.md`.
2. Practise each scenario in `docs/04-case-studies.md` on your own Windows test device or VM.
3. Read the TeamViewer SOP before connecting to another device.
4. Run the read-only script first and review its output.
5. Capture genuine screenshots in `evidence/`.
6. Update the evidence checklist only after completing the activity.

Professional standards
- Obtain permission before accessing or controlling a device.
- Verify the requester using the organisation's approved identity process.
- Never ask users to disclose passwords or MFA codes.
- Do not bypass MFA, security controls, encryption or organisational policy.
- Do not copy personal files or inspect unrelated private content.
- Explain potentially disruptive actions and obtain approval first.
- Record actions accurately; never claim a fix was successful until tested.
- Escalate suspected malware, data loss, security incidents or privileged-access issues promptly.

 References
- TeamViewer attended support: https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-remote/remote-control/provide-attended-remote-support/
- TeamViewer QuickSupport: https://www.teamviewer.com/en/solutions/use-cases/quicksupport/
- TeamViewer unattended access: https://www.teamviewer.com/en-us/global/support/knowledge-base/teamviewer-remote/remote-control/provide-unattended-remote-support/
- TeamViewer security statement: https://www.teamviewer.com/en/global/support/knowledge-base/teamviewer-remote/security/security-statement/
- Microsoft `ipconfig`: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig
- Microsoft `sfc`: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/sfc

repository description
Windows IT support portfolio featuring structured troubleshooting, PowerShell diagnostics, service-desk documentation and secure TeamViewer remote-support procedures.`

 topics
windows-troubleshooting, it-support` `help-desk` `teamviewer` `powershell` `remote-support` `windows-administration` `technical-support`
