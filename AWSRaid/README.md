# AWSRaid

## Scenario

> Your organization utilizes AWS to host critical data and applications. An incident has been reported that involves unauthorized access to data and potential exfiltration. The security team has detected unusual activities and needs to investigate the incident to determine the scope of the attack.

---

## Q1 — Identify the Compromised User Account

**Question:** Knowing which user account was compromised is essential for understanding the attacker's initial entry point into the environment. What is the username of the compromised user?

### 1. Splunk Data Reconnaissance

Before investigating the incident, the first step is to understand what telemetry is available in the Splunk environment.

**Discovering available indexes**

```spl
| eventcount summarize=false index=*
| table index count
```

<img width="646" alt="Available indexes" src="https://github.com/user-attachments/assets/76df45cb-db10-407d-8bee-aa8310cea674" />

The search reveals **five indexes containing events**.

**Discovering available sourcetypes**

```spl
| metadata type=sourcetypes index=*
| table sourcetype totalCount
```

<img width="593" alt="Available sourcetypes" src="https://github.com/user-attachments/assets/f70308c0-b102-4ebf-a01d-bf8861e1eddf" />

The environment contains only one available sourcetype:

- `aws:cloudtrail`

This indicates that the investigation will primarily rely on AWS CloudTrail logs, which record account activity and API events.

### 2. Exploring AWS Event Sources

Since the incident involves unauthorized access to AWS resources, the next step is to identify which AWS services generated events in the available logs.

```spl
index=* sourcetype="aws:cloudtrail"
| stats count by eventSource
| sort - count
```

<img width="556" alt="AWS event sources" src="https://github.com/user-attachments/assets/6562d1b3-c96c-44be-bb21-922a12c93a93" />

Among the discovered event sources, `signin.amazonaws.com` is particularly relevant because it handles AWS authentication-related events.

### 3. Investigating Authentication Activity

Filtering the events by the identified event source reveals **35 authentication-related events**.

```spl
index=* sourcetype="aws:cloudtrail" eventSource="signin.amazonaws.com"
```

<img width="582" alt="Signin events" src="https://github.com/user-attachments/assets/ef6d100f-74a8-4390-a5d6-d8acfaf1860f" />

To identify suspicious activity, the Interesting Fields panel in Splunk is examined.

An interesting field immediately stands out:

- `errorMessage`

It contains **19 events** with the value `Failed Authentication`.

### 4. Investigating Failed Authentication Attempts

The failed authentication events are investigated to identify potential suspicious source IP addresses.

<img width="722" alt="Failed authentication events" src="https://github.com/user-attachments/assets/8a0e6b77-a133-48c3-a68f-aea6e91aead9" />

<img width="886" alt="Authentication failure details" src="https://github.com/user-attachments/assets/9cfda8a4-acfa-4626-9d11-3da99d4e92c3" />

The investigation reveals a suspicious IP address:

`185.192.70.84`

This address is associated with **9 failed authentication attempts**, making it a potential indicator of unauthorized access activity.

### 5. Identifying the Compromised Account

Further examination of the CloudTrail authentication events reveals the username associated with the suspicious activity.

<img width="1072" alt="Compromised user identification" src="https://github.com/user-attachments/assets/a425a8f0-395f-4fc4-827d-ad607dffd5ea" />

<details>
<summary>Investigation result</summary>

**Compromised username:** `helpdesk.luke`

**Suspicious source IP:** `185.192.70.84`

</details>

**Answer:** `helpdesk.luke`

---

### Investigation Summary

| Indicator | Finding |
|---|---|
| Log source | AWS CloudTrail |
| Sourcetype | `aws:cloudtrail` |
| Relevant event source | `signin.amazonaws.com` |
| Authentication-related events | 35 |
| Failed authentication events | 19 |
| Suspicious source IP | `185.192.70.84` |
| Failed attempts from suspicious IP | 9 |
| Compromised username | `helpdesk.luke` |

**Key takeaway:** Initial reconnaissance of the SIEM environment is essential when investigating unfamiliar infrastructure. Discovering available indexes, sourcetypes and event fields makes it possible to build an investigation based on actual telemetry rather than assumptions.
