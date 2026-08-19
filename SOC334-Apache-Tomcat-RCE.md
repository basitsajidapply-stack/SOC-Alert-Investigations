# Incident Response Report: Apache Tomcat RCE Exploitation

## 1. Alert Summary
* **Rule Name:** SOC334 - Apache Tomcat RCE Exploitation Detected (CVE-2024-50379)
* **Severity:** Critical
* **Event ID:** 312
* **Alert Type:** Web Attack

## 2. Key Artifacts
* **Source IP:** 3.144.85.113
* **Target Hostname:** TOM-Upload01
* **Requested URL:** 172.16.20.47/upload.jsp
* **Uploaded File:** FILE.jsp
* **HTTP Method:** POST
* **Device Action:** Allowed

## 3. Investigation & Analysis
During the alert investigation, a POST request was identified originating from the external IP `3.144.85.113` targeting the internal server `TOM-Upload01`. 

The attacker leveraged an unpatched Apache Tomcat vulnerability to upload a malicious Java Server Pages script (`FILE.jsp`) via `multipart/form-data`. The firewall/WAF action was set to `Allowed`, meaning the payload successfully reached the target directory.

## 4. Verdict
* **Final Verdict:** True Positive (TP)
* **Reasoning:** Unauthorized external file upload attempt delivering an executable web shell script.

## 5. Recommended Containment & Remediation
1. **Isolation:** Immediately isolate `TOM-Upload01` from the internal network.
2. **Eradication:** Delete `FILE.jsp` from the web server upload directory.
3. **Patching:** Update Apache Tomcat to the latest version to patch CVE-2024-50379.
4. **Threat Hunting:** Check web server access logs for any follow-up commands executed via `FILE.jsp`.
