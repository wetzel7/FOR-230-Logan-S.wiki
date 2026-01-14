Domains:
consist of three general types of computers (domain controllers, member servers, client computers)
provide a central source of security and administrative control to a microsoft domain
categorized based on the version of the os running on DC
a domain can consist of any version of windows computers

each account assigned a unique security identifier

SIDs:


<img width="946" height="283" alt="{6CF18B32-B761-41F3-8F34-DC715E8E6E5E}" src="https://github.com/user-attachments/assets/68a7575b-e66d-44f3-8afe-e95b26dbf8c4" />

Well known:

<img width="840" height="327" alt="{F82F1CA8-181C-4393-904E-372E89F07994}" src="https://github.com/user-attachments/assets/2a9599ff-7415-41d4-bab4-dc3ce2aa96ea" />

Finding SIDs:

whoami /user or using wmic wmic useraccount get name,sid or if you know the username, wmic useraccount where name+"USER" get sid

Local accounts: 

stored in local computer's SAM and only valid on that computer

they can be:
* Computer accounts: represent a computer to the network
* User accounts: represents a user to the network
* Service accounts: represents a service to the network

Domain accounts:

stored in the active directory on a domain controller and valid throughout the domain

they can be: user accounts, computer accounts, service accounts

permissions

share permissions govern who has access to shared resources over a network