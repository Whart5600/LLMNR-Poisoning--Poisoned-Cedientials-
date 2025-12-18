# LLMNR-Poisoning--Poisoned-Cedientials-

Q1: In the context of the incident described in the scenario, the attacker initiated their actions by taking advantage of benign network traffic from legitimate machines. Can you identify the specific mistyped query made by the machine with the 
IP address 192.168.232.162?

<img width="1100" height="487" alt="image" src="https://github.com/user-attachments/assets/407d99d9-c759-4c16-b4f5-bc678d800a80" />


This IP address made a NBNS query for the mistyped of fileshare

fileshaare

Q2: We are investigating a network security incident. For a thorough investigation, we need to determine the IP address of the rogue machine. What is the IP address of the machine acting as the rogue entity?

<img width="996" height="97" alt="image" src="https://github.com/user-attachments/assets/3c9e9897-97a1-413b-819d-40cf30840cf4" />

There is one address that sent the previous NBNS response back to 192.168.232.162

<img width="1100" height="390" alt="image" src="https://github.com/user-attachments/assets/1ed5886f-482d-445f-b642-34052de42b55" />


This IP was not just responsed with 1 query but 2 of them which are fileshaare and prineter from the different IP addresses.

192.168.232.215

Q3: During our investigation, it’s crucial to identify all affected machines. What is the IP address of the second machine that received poisoned responses from the rogue machine?

192.168.232.176

Q4: We suspect that user accounts may have been compromised. To assess this, we must determine the username associated with the compromised account. What is the username of the account that the attacker compromised?

<img width="1100" height="397" alt="image" src="https://github.com/user-attachments/assets/08ae7cad-3580-48f9-8d95-72c9ad4f0477" />


I already knew the I.P 192.168.232.215 is an attacker, I made a query from  it and found the SMB2 session setup request packet with the same username.

janesmith

Q5: As part of our investigation, we aim to understand the extent of the attacker’s activities. What is the hostname of the machine that the attacker accessed via SMB?

<img width="1100" height="363" alt="image" src="https://github.com/user-attachments/assets/e6dabf5c-5772-4d75-8c63-165fe9460115" />


The answer could be found on SMB2 > Session Setup Request (0x01) > Security Blob > GSS-API Generic Security Service Application Program Interface > negTokenTarg > NTLM Secure Service Provider > NTLM Response > NTLMv2 Response

ACCOUNTINGPC
