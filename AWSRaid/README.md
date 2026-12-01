# AWSRaid 

# Scenario
> Your organization utilizes AWS to host critical data and applications. An incident has been reported that involves unauthorized access to data and potential exfiltration. The security team has detected unusual activities and needs to investigate the incident to determine the scope of the attack.


# Q1: Knowing which user account was compromised is essential for understanding the attacker's initial entry point into the environment. What is the username of the compromised user?

lets discover first the number of indexes we got in here :

<img width="646" height="460" alt="image" src="https://github.com/user-attachments/assets/76df45cb-db10-407d-8bee-aa8310cea674" />

we got five indexes that got events

next lets discover sourcetypes

<img width="593" height="343" alt="image" src="https://github.com/user-attachments/assets/f70308c0-b102-4ebf-a01d-bf8861e1eddf" />

we find that the only available sourcetype is `aws:cloudtrail`

since we know that the incident involves unauth access on AWS lets search for some initilal info first

lets Explore AWS event sources

<img width="556" height="532" alt="image" src="https://github.com/user-attachments/assets/6562d1b3-c96c-44be-bb21-922a12c93a93" />

we find the `signin.amazonaws.com` eventSource which might come in handy since the incident involves unauthorized access to data, lets put it in our search query

<img width="582" height="145" alt="image" src="https://github.com/user-attachments/assets/ef6d100f-74a8-4390-a5d6-d8acfaf1860f" />

applying this filter reveals 35 events, lets dig more and see if we can find anything else suspicious in these events by checking the Interesting Fields field in splunk


<img width="889" height="263" alt="image" src="https://github.com/user-attachments/assets/d652d15e-fb42-46ca-beb4-66cff6ef4d28" />

we find an interesting field named `errorMessage` that has 19 `Failed Authentication` as a value, lets check it out:

<img width="722" height="146" alt="image" src="https://github.com/user-attachments/assets/8a0e6b77-a133-48c3-a68f-aea6e91aead9" />

<img width="886" height="473" alt="image" src="https://github.com/user-attachments/assets/9cfda8a4-acfa-4626-9d11-3da99d4e92c3" />

we find a suspicious ip address `185.192.70.84` that triggered 9 failed authentications, which might mean its the attackers ip address, lets dig more:

<img width="1072" height="654" alt="image" src="https://github.com/user-attachments/assets/a425a8f0-395f-4fc4-827d-ad607dffd5ea" />

going through the logs we find the username of the account involved in the compromission

Ans: `helpdesk.luke`









