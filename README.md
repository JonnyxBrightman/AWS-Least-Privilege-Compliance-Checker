# AWS Least-Privilege Compliance Checker

## Project Overview

This project automates least-privilege assessments of AWS Identity and Access Management configurations. The Python-based checker enumerates IAM users and roles, analyzes attached and inline policies, identifies administrative access and wildcard permissions, calculates entity-level risk scores, and generates audit-ready JSON and CSV evidence.

The project is mapped to SOC 2 CC6.3 and NIST SP 800-53 AC-6, AC-6(1), and AC-6(2).

## Objectives

- Identify users and roles with excessive permissions
- Detect administrative policies and wildcard access
- Flag overly broad resource assignments
- Assign transparent risk scores
- Generate machine-readable audit evidence
- Validate remediation through repeat assessments

## Technologies

- Python
- boto3
- AWS IAM
- AWS CLI
- JSON
- CSV
- Devin Desktop / Windsurf IDE

## Compliance Mapping

| Framework | Control | Project Application |
|---|---|---|
| SOC 2 | CC6.3 | Reviews logical access permissions and identifies excessive access |
| NIST SP 800-53 | AC-6 | Assesses whether IAM permissions follow least privilege |
| NIST SP 800-53 | AC-6(1) | Identifies access to administrative and security functions |
| NIST SP 800-53 | AC-6(2) | Flags privileged permissions assigned to general-purpose identities |

## How It Works

1. Authenticates to AWS using a named AWS CLI profile
2. Enumerates IAM users and roles
3. Collects attached and inline policies
4. Identifies:
   - Administrator policies
   - Wildcard actions
   - Wildcard resources
   - High-risk IAM and STS actions
5. Calculates a risk score for each entity
6. Classifies entities as LOW, MEDIUM, HIGH, or CRITICAL
7. Generates detailed JSON and summary CSV evidence

## Risk Scoring

| Finding | Score |
|---|---:|
| Administrative policy | +50 |
| High-risk action | +20 |
| Wildcard action | +30 |
| Wildcard resource | +15 |

Risk levels:

- CRITICAL: 70 or higher
- HIGH: 40–69
- MEDIUM: 20–39
- LOW: Below 20

## Validation Scenario

The checker was tested through a controlled IAM scenario:

1. A baseline assessment returned no high-risk findings.
2. A test user was assigned `AdministratorAccess`.
3. The checker classified the user as HIGH risk.
4. An inline policy with `"Action": "*"` and `"Resource": "*"` was added.
5. The checker classified the user as CRITICAL risk.
6. The excessive permissions were removed.
7. A final scan confirmed that the user returned to LOW risk.

## Results

### Baseline

![Baseline compliance scan](screenshots/01-baseline-scan.png)

### Administrative Access Detected

![High-risk admin detection](screenshots/02-high-risk-detection.png)

### Wildcard Permissions Detected

![Critical-risk wildcard detection](screenshots/03-critical-risk-detection.png)

### Remediation Verified

![Remediation verification](screenshots/04-remediation-verification.png)

## Installation

Create and activate a Python virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

## Project Workflow

```text
AWS IAM
    │
    ▼
Python Analyzer (boto3)
    │
    ├── Enumerate IAM Users
    ├── Enumerate IAM Roles
    ├── Collect Policies
    ├── Detect Admin Access
    ├── Detect Wildcards
    ├── Calculate Risk Score
    │
    ▼
Generate Reports
    ├── JSON
    ├── CSV
    └── Executive Summary
```

## Validation

The analyzer was validated using four separate scenarios.

### Baseline Scan
- Read-only IAM environment
- No excessive permissions detected

### High Risk Test
- Created a test IAM user
- Assigned AdministratorAccess
- Analyzer detected HIGH risk

### Critical Risk Test
- Assigned wildcard permissions
- Analyzer detected CRITICAL risk

### Remediation Verification
- Removed excessive permissions
- Analyzer confirmed remediation

## Screenshots

### Baseline

![Baseline](screenshots/01-baseline-scan.png)

### High Risk Detection

![High Risk](screenshots/02-high-risk-detection.png)

### Critical Risk Detection

![Critical](screenshots/03-critical-risk-detection.png)

### Remediation Verification

![Remediation](screenshots/04-remediation-verification.png)

## Skills Demonstrated

- AWS IAM
- IAM Policy Analysis
- Principle of Least Privilege
- Python
- boto3
- AWS CLI
- Risk Scoring
- JSON Processing
- CSV Report Generation
- SOC 2 Control Mapping
- NIST 800-53 AC-6
- Security Automation

## Attribution

This project was completed through the GRC Engineering Club AWS
Least-Privilege Compliance Checker lab.

The original lab materials and starter analyzer were provided by the
GRC Engineering Club. My work included configuring AWS, creating a
least-privilege analyzer identity, validating controlled IAM risk
scenarios, remediating findings, sanitizing evidence, and documenting
the results.

The community-provided source code is retained only in the private
version of this repository and is not publicly redistributed without
authorization.
