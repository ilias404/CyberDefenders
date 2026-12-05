# AWSRaid

## Scenario

> Your organization utilizes AWS to host critical data and applications. An incident has been reported that involves unauthorized access to data and potential exfiltration. The security team has detected unusual activities and needs to investigate the incident to determine the scope of the attack.

---

## Q1: Knowing which user account was compromised is essential for understanding the attacker's initial entry point into the environment. What is the username of the compromised user?

Before investigating the incident, let's first discover what data is available in our Splunk environment.

**Discovering available indexes**

```spl
| eventcount summarize=false index=*
| table index count
```

<img width="646" alt="Available indexes" src="https://github.com/user-attachments/assets/76df45cb-db10-407d-8bee-aa8310cea674" />

We discover **five indexes containing events**.

Next, let's identify the available sourcetypes.

```spl
| metadata type=sourcetypes index=*
| table sourcetype totalCount
```

<img width="593" alt="Available sourcetypes" src="https://github.com/user-attachments/assets/f70308c0-b102-4ebf-a01d-bf8861e1eddf" />

We find that the only available sourcetype is `aws:cloudtrail`.

Since the incident involves unauthorized access to AWS resources, let's explore the available AWS event sources to identify potentially relevant activity.

```spl
index=* sourcetype="aws:cloudtrail"
| stats count by eventSource
| sort - count
```

<img width="556" alt="AWS event sources" src="https://github.com/user-attachments/assets/6562d1b3-c96c-44be-bb21-922a12c93a93" />

We identify `signin.amazonaws.com`, which is particularly interesting because it handles AWS authentication-related events.

Let's filter our search using this event source.

```spl
index=* sourcetype="aws:cloudtrail" eventSource="signin.amazonaws.com"
```

<img width="582" alt="Signin events" src="https://github.com/user-attachments/assets/ef6d100f-74a8-4390-a5d6-d8acfaf1860f" />

The search returns **35 events**. To identify potentially suspicious activity, let's examine the Interesting Fields panel in Splunk.

<img width="889" alt="Interesting fields" src="https://github.com/user-attachments/assets/d652d15e-fb42-46ca-beb4-66cff6ef4d28" />

An interesting field stands out: `errorMessage`, which contains **19 events** with the value `Failed Authentication`.

Let's investigate these failed authentication attempts.

<img width="722" alt="Failed authentication events" src="https://github.com/user-attachments/assets/8a0e6b77-a133-48c3-a68f-aea6e91aead9" />

<img width="886" alt="Authentication failure details" src="https://github.com/user-attachments/assets/9cfda8a4-acfa-4626-9d11-3da99d4e92c3" />

We discover a suspicious IP address: `185.192.70.84`, which is associated with **9 failed authentication attempts**. This could indicate an attempt to gain unauthorized access.

Let's dig further into the authentication logs to identify the account involved.

<img width="1072" alt="Compromised user identification" src="https://github.com/user-attachments/assets/a425a8f0-395f-4fc4-827d-ad607dffd5ea" />

After examining the logs, we identify the compromised account.

**Answer:** `helpdesk.luke`

---

## Q2: We must investigate the events following the initial compromise to understand the attacker's motives. What is the timestamp for the first access to an S3 object by the attacker?

Let's start by discovering which S3-related event sources exist:

<img width="389" height="453" alt="S3 event sources" src="https://github.com/user-attachments/assets/ca25e71d-c2a0-4c24-80d0-d6de3e85a9c6" />

Then, let's investigate the S3 object-related API calls to identify potentially relevant activity, particularly `GetObject` events, which indicate attempts to retrieve objects from S3 buckets.

<img width="555" height="452" alt="S3 API calls" src="https://github.com/user-attachments/assets/df0618b2-6b72-4b8f-96c6-f55bc0d6bb3f" />

To narrow down the investigation, we filter the events using the compromised account `helpdesk.luke` and focus on `GetObject` requests. Sorting the results chronologically allows us to identify the first recorded S3 object access.

<img width="1055" height="526" alt="image" src="https://github.com/user-attachments/assets/86a03b36-53c6-4fef-8d6d-426a254cb1ed" />

**Answer:** `2023-11-02 09:55`

---

## Q3: Among the S3 buckets accessed by the attacker, one contains a DWG file. What is the name of this bucket?

Since we're looking for a DWG file, we can narrow down the previous S3 `GetObject` search by filtering for object keys ending in `.dwg`.

<img width="1274" height="344" alt="image" src="https://github.com/user-attachments/assets/0138a995-2b10-44cc-8e7a-51ab7824ea8f" />

The search returns the S3 object matching the `.dwg` extension, allowing us to identify the bucket containing the file.

**Answer:** `product-designs-repository31183937`

---

## Q4: We've identified changes to a bucket's configuration that allowed public access, a significant security concern. What is the name of this particular S3 bucket?

To identify the bucket whose configuration was modified to allow public access, let's investigate S3 bucket configuration-related API calls.

We'll focus on the following events:

- `PutBucketAcl`
- `PutBucketPolicy`
- `PutBucketPublicAccessBlock`

These API calls can reveal modifications to bucket permissions and public access settings.

```spl
index=* sourcetype="aws:cloudtrail" eventSource="s3.amazonaws.com"
| search eventName IN ("PutBucketAcl", "PutBucketPolicy", "PutBucketPublicAccessBlock")
| table _time userIdentity.userName sourceIPAddress eventName requestParameters
| sort 0 _time
```

<img width="568" height="605" alt="image" src="https://github.com/user-attachments/assets/79b081b0-4d0a-48d5-a434-57930f49bcc0" />


By examining the resulting events and their `requestParameters`, we can identify which S3 bucket had its configuration modified.

**Answer:** `backup-and-restore98825501`

## Q5: Creating a new user account is a common tactic attackers use to establish persistence in a compromised environment. What is the username of the account created by the attacker?

Creating a new IAM user is a common persistence technique that allows an attacker to maintain access to a compromised AWS environment.

Let's search CloudTrail events for IAM user creation and login profile creation.

```spl
index=* eventName="CreateUser" OR eventName="CreateLoginProfile"
```

<img width="824" height="843" alt="image" src="https://github.com/user-attachments/assets/c6234ac8-c3a1-4ce4-8ff4-f3242cc6e3dd" />

By examining the resulting events, we can identify the newly created account through the `requestParameters.userName` field.

The investigation reveals a newly created IAM account.

**Answer:** `marketing.mark`

## Q6: Following account creation, the attacker added the account to a specific group. What is the name of the group to which the account was added?

After creating the new IAM account `marketing.mark`, let's investigate whether the attacker assigned it to an IAM group.

AWS CloudTrail records this operation through the `AddUserToGroup` event.

```spl
index=* eventName="AddUserToGroup"
```

<img width="805" height="801" alt="image" src="https://github.com/user-attachments/assets/23fea23f-f00a-4cb8-a993-a69cdf4d5ecd" />

By examining the resulting events and their `requestParameters`, we can identify the group to which the newly created account was added.

**Answer:** `Admins`

---

## Conclusion

The investigation uncovered several suspicious activities within the AWS environment, revealing a sequence of actions consistent with an account compromise followed by persistence and potentially unauthorized data access.

The investigation identified `helpdesk.luke` as the compromised account, with suspicious authentication activity originating from `185.192.70.84`. Subsequent CloudTrail events revealed S3 object access, including a DWG file stored in `product-designs-repository31183937`.

The investigation also uncovered modifications to the `backup-and-restore98825501` bucket's configuration that allowed public access, introducing a significant data exposure risk.

Finally, evidence of persistence was identified through the creation of a new IAM account, `marketing.mark`, which was subsequently added to the `Admins` group.

This lab provided practical experience in investigating AWS CloudTrail logs using Splunk, discovering unfamiliar SIEM data sources, identifying suspicious API activity, and tracing potential attacker actions across AWS services.
