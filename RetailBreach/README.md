# RetailBreach

# Scenario 
> In recent days, ShopSphere, a prominent online retail platform, has experienced unusual administrative login activity during late-night hours. These logins coincide with an influx of customer complaints about unexplained account anomalies, raising concerns about a potential security breach. Initial observations suggest unauthorized access to administrative accounts, potentially indicating deeper system compromise.
>
> Your mission is to investigate the captured network traffic to determine the nature and source of the breach. Identifying how the attackers infiltrated the system and pinpointing their methods will be critical to understanding the attack's scope and mitigating its impact.

# Q1: Identifying an attacker's IP address is crucial for mapping the attack's extent and planning an effective response. What is the attacker's IP address?

To identify the potential attacker's IP address, we first examined the captured network traffic using Wireshark's Statistics → Conversations feature.

This view provides an overview of network communications, including the source and destination IP addresses, packet counts, and transferred data.

<img width="1303" height="174" alt="image" src="https://github.com/user-attachments/assets/dff5aef9-1815-4c83-9b12-8fc3e20c85aa" />

Among the observed conversations, an interesting communication was identified between the following IP addresses:

- 111.224.180.128
- 73.124.17.52

To determine which address belonged to the attacker, we further examined the HTTP traffic exchanged between these hosts.

<img width="1915" height="177" alt="image" src="https://github.com/user-attachments/assets/7ecfaab7-d885-46ab-8d76-ba788bfe5e26" />

The analysis revealed that 73.124.17.52 was responding to HTTP requests, indicating that it was acting as the server. Consequently, 111.224.180.128 was identified as the source of the suspicious requests and the likely attacker.

Ans: `111.224.180.128`

# Q2: The attacker used a directory brute-forcing tool to discover hidden paths. Which tool did the attacker use to perform the brute-forcing?















