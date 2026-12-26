# Log4j vulnerability review and ransomware recovery

**Karl Davis, MBA · Cybersecurity lab · December 2026**

I worked through two security tasks. The first involved turning a critical vulnerability notice into a plan that system owners could act on. The second involved using Python to attempt file recovery in a controlled environment.

## From advisory to action

I reviewed CISA advisories on Apache Log4j (CVE-2021-44228) and ransomware threats. I then checked an infrastructure inventory for systems that might be affected, identified asset owners and prepared a technical advisory covering business risk, patching and verification.

The most important distinction was between a system that needed investigation and one confirmed to be vulnerable. An inventory entry gave me a starting point for contacting the owner. Confirming exposure required evidence about the component and version in use.

## Advisory summary

**Audience** — Application owners and infrastructure teams

**Business risk** — An affected Log4j Core component could allow unauthorized code execution. For a business service, that could mean downtime or exposure of sensitive information.

| Decision | Action for the owner | Evidence to report |
| --- | --- | --- |
| Is the service affected? | Compare the deployed component and version with Apache’s advisory. | Service name, owner, component and version |
| What needs attention first? | Prioritize confirmed exposure on public-facing or business-critical services. Track unknown versions for follow-up. | Exposure, business impact and target date |
| How should the team respond? | Apply the supported vendor update or document interim mitigation and its limits. | Change record and deployed version |
| Can the finding close? | Recheck the deployed component and confirm the service still works. | Verification result, date and any remaining issues |

This summary describes the recommendations I prepared. The exercise ended at the advisory stage. Deployment and verification remained with the system owners.

[Apache Logging Services security advisories](https://logging.apache.org/security.html) · [CVE-2021-44228 record](https://nvd.nist.gov/vuln/detail/CVE-2021-44228)

## Python recovery exercise

In a separate ransomware response lab, I worked with a Python starter template and a password-protected ZIP archive. I used Python’s `zipfile` library to attempt extraction and report whether the exercise produced a match.

The scope was limited to the archive. Recovering a file alone would leave two questions open for an incident responder. Is the recovered content intact? Is the system safe to return to service?

[Back to my portfolio](https://github.com/kdavis46)
