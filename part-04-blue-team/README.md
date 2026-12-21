# Part 4: the blue team meets real alerts

Blog post: [The blue team meets real alerts](https://cloud-secure.ai/microsoft-perception-part-4/)

## Generate a test alert

Use Microsoft's documented detection test: [Run a detection test on a device recently onboarded to Microsoft Defender for Endpoint](https://learn.microsoft.com/defender-endpoint/run-detection-test).

Run it from an **elevated Command Prompt**, as the documentation says. In our lab, running it from PowerShell ISE executed the commands but raised no alert.

Tell your security operations team before you generate test alerts. In our lab, the Attack Investigation Agent also reviewed the admin activity around the alert.

## Find the test alert and its activity

Run these in Defender XDR advanced hunting:

- [`Find-DetectionTestActivity.kql`](Find-DetectionTestActivity.kql): test alerts and the devices they were raised on, so you can pick the alert to give to the Investigate attack playbook.
- [`Find-DetectionTestCommand.kql`](Find-DetectionTestCommand.kql): the detection test command and the process that launched it. If you ran it from PowerShell ISE, this shows `powershell_ise.exe` as the parent.

## What we found

- The Triage Agent rejected the test alerts with "This alert isn't supported yet".
- The Attack Investigation Agent returned a correct verdict (True Positive, security testing) in about 30 minutes.

---
Seán O'Farrell, [cloud-secure.ai](https://cloud-secure.ai/)
