# Active Directory Lab 

## Summary
In this lab, I configured DHCP to automatically assign IP addresses to client devices. I also added a password policy to ensure users created strong and secure passwords. I created Group Policy Objects to restrict access to the control panel. 
I configured automatic installation of Google Chrome for all users, and configured Wireshark to be available for IT users to download directly from the Windows Server. 
I created a shared folder for all users and mounted it as the H drive. Overall, I learned about Windows administration, permissions and the relationship between users, OUs and GPOs.

## Note on AI Use
ChatGPT assisted me in planning out this lab and I received significant help troubleshooting errors from AI. Specifically, ChatGPT suggested: adding a GPO to remove Control Panel access, adding a secure password policy, adding Network Drive
Mapping and automatic/group software installation, among possible other, smaller suggestion.  
I tried to do as much of this lab hands-on as possible to build confidence with these crucial IT tools. 
ChatGPT helped with setting up this lab, troubleshooting the assigned software installation and troubleshooting the shared folder for all users not appearing. 
Additionally, naming most aspects of this project and the packages to install were based off of ChatGPT suggestions. AI made suggestions for the outlining and possibly editing of this report, but the ideas are my own. 
There are likely other uses of AI not specifically documented here, but my goal with this lab was to learn. ChatGPT's guidance was helpful for troubleshooting and planning, though I do feel I learned through this project.

## Introduction
Active Directory (AD) is a major tool for Identity and Access Management in many corporate offices. I wanted to build a fundamental understanding of AD in order to expand my IT and cybersecurity knowledge to best contribute to company IT
infrastructure. This lab includes configuring a lab environment, setting up DHCP to manage IP addresses, creating organizational units (OUs), groups and users, adding shared folders and automatically publishing and assigning software. 

## Lab Setup
For this lab, I decided on Linux Mint for my host operating system, as I had issues configuring Windows to run on this machine. Using VirtualBox, I made two Windows 10 virtual machines, though I only ended up using one of them.
I had initially wanted to do this lab using Windows 11; however, the hardware I was working with was unsupported and I was forced to switch to an older Windows version. 
I leveraged Windows Server 2022 for my server operating system, and chose to include the GUI as it is helpful for building skills. 

## Configuring Windows Server and DHCP
When I created my Windows 10 Virtual Machine, I gave it an IP address of 192.168.10.50 and I gave my server an IP address of 192.168.10.10. Initially, I had issues pinging between devices, but ChatGPT helped me fix the firewall issues. 
One of my first tasks was to configure DHCP in order to automatically assign an IP address to this machine. To accomplish this, I configured the adapter on Windows 10 to accept an automatically assigned IP address. 
I then added a scope on Windows Server:  
<img width="514" height="425" alt="Screenshot showing the DHCP range of 192.168.10.51-192.168.10.100 with a subnet mask of 255.255.255.0" src="https://github.com/user-attachments/assets/24fe54fc-03e8-4b99-b30d-383082bc7729" />  
Additionally, I set the lease duration for 30 minutes, in case I wanted to change the IP address range for testing. I then joined the domain as an administrator on the Windows 10 machine and found the following:  
<img width="292" height="74" alt="Screenshot showing the DHCP went through successfully, as the Windows 10 machine has an IP address of 192.168.10.51, a DNS server of 192.168.10.10 and a Primary DNS suffix of lab.com" src="https://github.com/user-attachments/assets/73566944-4600-42e1-92ac-26296d5258e1" />  

We can see that the IP address has switched to 192.168.10.51 from the original 192.168.10.50, proving that the DHCP service is running correctly. We can also see that the DNS suffix matches the name of the domain, which I named lab.com. Because the DHCP service is working correctly we can also conclude that DNS is working properly. 
(This insight and the lab.com name both came from ChatGPT)

## Creating Users and Groups
Once I had my Windows 10 instance connected to the domain, and configured DHCP on Windows Server, it was time to begin working with the identity aspect of Active Directory. I started by creating two new users: John Doe and Jane Smith. 
I then created a Finance Group and added John Doe to it. From there, I created a GPO to disable access to the Control Panel:  
<img width="659" height="612" alt="Screenshot showing a policy which prohibits access to the Control Panel and PC settings being enabled, with a description of the policy" src="https://github.com/user-attachments/assets/d28ffb27-498b-4858-8da7-08bb13b3f183" />  

I attempted to add this GPO to the Finance group, and tested it by logging in as John Doe. I was able to successfully open the Control Panel. Looking back on it, the reason I could open the Control Panel was because I tried to attach a GPO 
to a group, but GPOs must be attached to either Computers or Users. (ChatGPT helped teach me this distinction.) Because the group was not showing up in the Group Policy Management page, I went back and created a new OU called LabUsers with 
some help from ChatGPT. I then added Jane Smith to this OU, and restarted the Windows 10 instance. When I logged in, I found Jane Smith was not able to open the Control Panel:  
<img width="538" height="125" alt="Error message showing: 'This operation has been cancelled due to restrictions in effect on this computer.'" src="https://github.com/user-attachments/assets/89db21f5-16cc-4ac5-a1b5-3248a67d9240" />  
From there, I moved on to creating a Group Policy Object that removed more administrative tools. I added the “Remove Add or Remove Programs”, “Hide Windows Marketplace” and “Remove Task Manager” (from the Ctrl+Alt+Delete options). 
I created a new OU called RestrictedLabUsers and made a user named Julian Baker who I put in this OU. I then logged in as Julian Baker to test the rule, and found that this user could not open Task Manager from the Ctrl+Alt+Delete menu:  
<img width="235" height="273" alt="Screenshot showing the Ctrl+Alt+Delete menu consisting of Lock, Switch user, Sign out and Change a password. Task Manager is not an option" src="https://github.com/user-attachments/assets/533431b8-0987-469d-9f32-13cab2775cb4" />  

Initially, I had thought that the user still had access to “Add or Remove Programs” but upon reflection, I am unsure. The policy may have been for older versions of Windows, or it may have successfully worked.  
Next, I moved on to adding a secure password policy.  


## Adding Secure Password and PIN Rules

Initially, rather than implementing rules for the user’s password, I added rules for the user's PIN. I selected the following:  
- Require digits
- Require lowercase letters
- Minimum PIN length (8)
- Expiration (30 Days)
- Require special characters
- Require uppercase letters
I named this policy “Enforce Strong Password” and I attached it to LabUsers. This wasn’t exactly what I was aiming for with the secure password policy and so I found a Microsoft guide on creating a secure password.
I selected the following requirements:
<img width="846" height="572" alt="Screenshot showing the password had a minimum length of 8 characters, max length of 24. It must also meet complexity requirements, and users must change their password after a certain amount of time. There is a minimum amount of time before they can change their passwords, and  an account lockout policy." src="https://github.com/user-attachments/assets/328ef361-5b17-4d62-89c7-afb8cab5e8ce" />
To test this policy, I created a new user named Jacques Brown. I specifically had this user change their password on the next login. We can see the password policy working:
<img width="927" height="211" alt="Screenshot showing the password could not be updated because it did not meet requirements" src="https://github.com/user-attachments/assets/4b878b7f-d4ee-4991-b864-8260f63f5d47" />  
Once I used a more secure password, this user was able to update their password. 
From here, I moved on to adding shared folders.

## Shared Folders
Initially, I wanted to add a second disk to my Windows Server VM in order to hold files for shared folders. I started with a second drive of 15 GB. I attempted to mount it as Disk F, and make a storage pool, but I got an error. 
I suspected this error was a result of using a disk that was too small, and so I remade the disk with 40 GB instead. I initialized the drive, and tried using the storage wizard, which failed. 
From there, I made the drive into a storage pool and attempted to add a virtual disk, which failed because it needed multiple drives. 
I did try deleting this drive and adding two more; however, I ultimately went with shared folders on the Desktop. 
Looking back, this is not the right way to solve this particular problem, and I more correctly implemented a shared folder in the “Shared Folder for All LabUsers” section. 
To begin making shared folders, I created a LabFiles folder on the Desktop and made Finance, IT and HR folders (ChatGPT name suggestions). I then shared the Finance folder with the Finance group.

<img width="589" height="397" alt="Image showing the Finance folder being shared, with the path it is shared to" src="https://github.com/user-attachments/assets/02ce24e8-d355-488f-b304-1b5286959700" />  

I logged in as an admin to the John Doe account (who is a member of the Finance group) and added a network location related to the shared folder. 
From there, I was able to open the folder in Microsoft Edge, and later, in File Explorer.
<img width="757" height="162" alt="Image showing the Finance shared folder with a single file, named Hi" src="https://github.com/user-attachments/assets/cb18c036-cbdf-40b5-8724-103265169cab" />

N.B. After doing this lab, I understand the importance of not storing shared files on an account like “Administrator”. To see a more correct version (and my learning process) see the “Shared Folder for All LabUsers” section.  

I then repeated this process with the HR and IT groups. Next, I made HR and IT groups. In them, I added the Jackson Booker user to the HR group, and I added the Jen Miller user to the IT group. 
I repeated the process to add the HR shared folder, but ran into an issue where I initially could not see the folder in File Explorer, although I could see it in Edge. I added a network location with a shorter path, and it worked successfully.
Once I had the HR and IT shared folders working, I tested their security by attempting to access the IT folder with John Doe, who was only in the Finance Group. I tried to add the path as a network location, and found:  

<img width="573" height="471" alt="Screenshot showing Add Network Location had the error 'The folder you entered does not appear to be valid. Please choose another.'" src="https://github.com/user-attachments/assets/90840a39-c581-45a2-9df1-c759f7a8bb60" />  

Next, I moved on to trying to add Network Drive Mapping  

## Network Drive Mapping
Much like the previous section, I made some mistakes in this section. To see a more proper solution to adding Network Drive Mapping, please see the “Shared Folder for All LabUsers” section below. 

I started by making three organizational units, Finance, HR and IT. I then made three more proper shared folders by creating a shared folder inside each of these OUs.  
<img width="419" height="363" alt="Screenshot showing the creation of the Finance Files shared folder with a path to the Finance folder shared in the previous section" src="https://github.com/user-attachments/assets/a6cb3150-a2d4-4888-951a-7eff462a42c1" />  

I mapped these shared folders to the folders I made when I created the network shares. I then started making a Drive Map, to map these Folders to the F: drive for each group. 
For this part of the project, I was following a guide which told me to check “Run in logged-on user’s security context (user policy option)” and “Item-level targeting”.  
<img width="961" height="437" alt="'Run in logged-on user’s security context (user policy option)' and 'Item-level targeting' along with the OUs being IT and LabUser and the Domain Controller being lab and com" src="https://github.com/user-attachments/assets/76188d72-bec7-4e31-bfa2-f266c1f055a0" />  

I then ran gpupdate /force logged in as an Admin on Windows 10, to refresh the group policy. From there, I logged in as John Doe (Finance user) and saw:  

<img width="777" height="595" alt="Screenshot showing the Finance folder from before, but no listed F: drive" src="https://github.com/user-attachments/assets/0c1a7e0b-b2ca-4cf9-9780-8f4468851e68" />  
At the time, I had noticed the folder was not listed under F:, but I had assumed that was because I had already mounted the drive. 
I went through this process again later on, and came to a more correct result, but first wanted to explore automatically installing software. 

## Publishing and Assigning Software for Users
I followed a Microsoft guide for adding a program installer to automatically install programs to user PCs. I began by connecting my Windows Server instance to the Internet, and downloaded a Wireshark .msi file as my first installer. 
I created a network share for it as well:  
<img width="586" height="429" alt="Screenshot showing network share for a folder with Administrator as the owner and IT with Read access" src="https://github.com/user-attachments/assets/39751d5e-6e79-4bdb-ad6b-ff3ad673c5bf" />  
Next, I made a new GPO for the installation and added the path of the shared folder containing the Wireshark .msi. I chose to Assign the software, so that it automatically installs:  
<img width="788" height="49" alt="Screenshot showing the software install policy. It is an assigned software of Wireshark 4.6, with the path to the Wireshark .msi file" src="https://github.com/user-attachments/assets/1199b8c0-7498-4f0c-98f1-616d24e3e993" />  

I then ran gpupdate /force as the Admin account on Windows 10. Next, I added this GPO to the IT OU, before adding the IT, HR and Finance groups to their respective OUs. I then logged out as Jen Miller (IT Account) and ran gpupdate /force 
as Admin again. Then, I logged back in as Jen Miller but this machine still did not have Wireshark installed. I added the Jen Miller user account to the IT OU. At this point, I had thought that adding a group which contained users to the 
OU would also apply any GPO applied to the OU to the users in the group. This is not how AD works, though I corrected my understanding in the next section. I then removed the GPO which limited Control Panel access, in case that was getting
in the way (though I do not believe it applied to this account). I changed the GPO to publish the software rather than assign it, and then restarted both the client and server after running gpupdate /force.
Once I went into Control Panel → Programs → Get Programs, I could see the option to install Wireshark:  

<img width="761" height="258" alt="Screeenshot showing inside of Get Programs there is the option to install Wireshark" src="https://github.com/user-attachments/assets/fbca9644-7c1b-4ef3-b7a1-e763f37acc80" />  

I installed Wireshark, and while it would need Npcap to operate, it opened successfully:  
<img width="1663" height="682" alt="Screenshot showing the Wireshark application, which mentions installing Npcap" src="https://github.com/user-attachments/assets/12237522-2ad4-4ae8-b0fe-81dfb56eef4f" />

While this did work, I wanted to assign software so it would download automatically. I tried finding .msi files for Microsoft Office, LibreOffice, and Slack though none of them worked out. I asked ChatGPT for suggestions, and settled on
Chrome Enterprise. I assigned the installer rather than publishing it:  
<img width="923" height="50" alt="Screenshot showing the software install policy. It is an assigned software of Google Chrome 143.0, with a path to the .msi installer" src="https://github.com/user-attachments/assets/17020666-9643-41bc-bac9-56c885641ede" />  
And I added the policy to the IT, HR and Finance OUs. After restarting both the client and server, and running gpupdate /force, this still did not automatically download the software. I asked ChatGPT for guidance, and found that 
I had to apply the policy in the “Computer Configuration” rather than the “User Configuration” section:  
<img width="1109" height="283" alt="Screenshot showing the previous policy, but now under Computer Configuration rather than User Configuration" src="https://github.com/user-attachments/assets/a615de4a-76d5-452b-9446-7bfaa71ff6a5" />  
I moved the Windows 10 computer into the LabUsers OU, and then ran gpupdate /force one more time, which told me there were policies that required a restart. After restarting, Chrome still was not installed. 
I consulted ChatGPT which told me the permissions I added for the shared installer folder only included groups, which did not include the computer. 
I added permissions for Authenticated Users (Which seemed to disappear after I closed the share page, and I had to readd them for this screenshot):  
<img width="584" height="436" alt="Screenshot showing the share now includes Administrator as the owner, and Authenticated Users, Finance, HR and IT with Read privileges" src="https://github.com/user-attachments/assets/edc1580a-3400-4b03-ba2d-2f99026a1c01" />  
After adding the permissions, Chrome automatically installed:  
<img width="750" height="484" alt="Screenshot showing Google Chrome installed on a Windows desktop" src="https://github.com/user-attachments/assets/71057dc1-b39d-45e5-bb19-199c05e138f8" />  
Overall, this process taught me about how assigning software must be done to a computer, rather than a user. On the other hand, software can be published to users, so that they can choose to install it. Regardless, the right permissions must be in place so that the entity installing the software has access to the installer. 
As the last part of this lab, I wanted to revisit the shared folder, to have organizational documents shared to all users. 
##  Shared Folder for All LabUsers
I began by making a folder named Organization Documents, which I initially shared with Authenticated users. I had some issues with the name, because it contained a space, so I renamed it to OrganizationDocuments to prevent issues. 
Next, I added a shared folder inside of LabUsers with the path to OrganizationDocuments:  
<img width="382" height="438" alt="Screenshot showing the OrganizationDocuments share path, which features some forward slashes which are incorrect" src="https://github.com/user-attachments/assets/d50d0ad3-a645-479d-b465-5f6dc9c6241c" />  
Once again, I made this folder on the Administrator Desktop, which I will fix soon. I then updated my GPO which contained the other Drive Maps to add this shared folder as the G drive:  
<img width="385" height="438" alt="Screenshot showing a new Drive for a mapped drive, with a path to the OrganizationDocument shared folder, the letter G assigned to the drive and Show this drive and Show all Drives checked. Reconnect is not checked." src="https://github.com/user-attachments/assets/35b508ff-739d-42a6-9314-b3248db91c51" />  
At this point, I also changed the folder to be shared with Users rather than Authenticated users. I made a LabUsers group, because I could not share the folder directly with LabUsers OU. I could not see the shared folder as a drive after
using either the Drive Maps tool in Group Policy Management or making a Network Drive in the Active Directory Users and Computers tool. I then consulted ChatGPT.  
Initially, (with ChatGPT’s help) I explored this being a DNS issue, rather than a permissions issue. ChatGPT explained that storing a folder on the Administrator desktop is inconsistent and only works when the Administrator is logged in.
This is why I could not mount the drive, so (at ChatGPT’s suggestion), I made a folder directly on the C drive, specifically called OrganizationDocuments and shared it. 
Initially, when making the Drive Map, I had started the path with //, instead of the correct \\, but ChatGPT helped me correct this error. I mounted that folder as the H: drive for LabUsers:  
<img width="683" height="41" alt="Screenshot showing the Drive Map for the H: drive, with a path to the OrganizationDocuments folder." src="https://github.com/user-attachments/assets/7baec163-79b0-4280-b857-25a92e7ef31d" />  
This drive successfully appeared for one user, but not the others. The reason for this was because I had added the groups to their respective OUs, and the Users to those groups.
I had not realized that adding a group to the OU does not apply the rules of that OU to the Users in the group.
Once I had added the Users to their respective OU, I was able to see the OrganizationPolicy Drive. (ChatGPT helped explain this to me) Note that when creating the Drive Map, I changed the name from OrganizationDocuments to OrganizationPolicy
to clearly see which drive I was working with.  
<img width="744" height="190" alt="Screenshot showing the jmiller (Jen Miller) user can see the OrganizationPolicy H: folder." src="https://github.com/user-attachments/assets/70ea0a35-01a4-492f-838c-05be8f820a31" />  
I also logged in as Jacques Brown, who could not see the folder because they were not part of the LabUsers OU. 
<img width="1280" height="393" alt="Screenshot showing the jbrown (Jacques Brown) user cannot see the OrganizationPolicy H: folder." src="https://github.com/user-attachments/assets/1b317cde-e231-4d46-80ca-8f9754d30e9b" />
Lastly, I had initially directly attached this policy to the Finance OU. 
I went back to remove it because the Finance OU should automatically inherit it from the LabUsers OU. I logged in as John Doe, to check:  
<img width="644" height="277" alt="Screenshot showing the jdoe (John Doe) user can see the OrganizationPolicy H: folder." src="https://github.com/user-attachments/assets/389fdc2e-28bc-41af-9dd3-1af48148f566" />


## Conclusions and Takeaways 
Overall, while this lab was quite a time investment, I learned a lot. I better understand the relationship between OUs and Groups. 
I’ve learned fundamental system administration skills, including writing policies and attaching them, managing shared folders and configuring software to automatically install. 
I created a password policy to enforce organizational security, and I learned about the role Windows Server and Active Directory can play in defining an organization's IT operations.
I am excited to expand this knowledge in the future through employment.  
With more time, I would try to clean up my environment more. I would remove the unnecessary shared folders, and remake them more properly. I would also consider seeing real-world AD policies, and understanding what they do in order to 
build a strong capability for AD.
Thank you for reading!

