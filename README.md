<br><h1 align="center">Network File Sharing and Permissions</br>
<br>
<img src="https://cdn-icons-png.flaticon.com/512/3979/3979461.png" height="200" width="225"/>
</br>
</h1>
This tutorial will show you how to provision file access permissions across your network, between a variety of users and accounts within Active Directory. We will be using a preconfigured Windows 10 VM and a Windows Server with Active Directory set up (again 🤓)
<br/>


<h2>Databases & Programs Used</h2>
<p>
 
- <b>Notepad</b>

- <b>Active Directory</b>

</p>

<h2>Environments Used</h2>
<p>
 
- <b>Windows 10 Enterprise</b> (22H2)
- <b>Windows Server Datacenter: Azure Edition</b> (2022)

<h2>Prerequisites</h2>

- <b>Create a new group named "Domain Admins" in Active Directory</b>

<h2 align="center">Creating file sharing folders</h2>

<p>Access your Windows Server client and create four folders on your \C: drive, "accounting, no-access, read-access, and read-write-access". This will help us remember what permissions to give each folder for file sharing over the network. Then, open the folder properties > Sharing and click "Share" to provision access. Give the Domain Users read and write permissions to "read-write-access", read access to "read-access", and Domain Admins read and write access to "no-access". You can leave "accounting" alone for now.
<br><img src="https://github.com/user-attachments/assets/742625d6-3657-45c3-b1ec-c75c1a911177" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/ba7199b5-9f44-4c4c-83bb-98ffcc94480c" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/be110689-7380-4a98-9df2-e815b32f35a1" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/153e38c5-9bc0-4419-a58e-edec9c26d92e" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/8c3ce34e-1b9a-468a-9b43-b9fabe843e51" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're satisfied with an amount of user creations, you can stop the script and view all created users in the OU folder that you set the script to place the users in on Active Directory. Then, choose and access one of the users account properties. Keep note of this user and password (located in line 2 of Powershell ISE script we ran) for later.
<br><img src="https://github.com/user-attachments/assets/d4966dcc-3aaa-4710-b209-10078e4830a4" height="75%" width="100%"/>
<br/>
</p>

<p>Log into your Windows 10 client with administrative credentials and right-click the Windows icon > System > Remote Desktop > then click Select users that can remotely access this PC. Enter "Domain Users" in the open field and click "OK". This will effectively allow all users that we just created to access and sign into this Windows 10 client.
<br><img src="https://github.com/user-attachments/assets/d37c8277-8b0c-499d-9891-bcade8605591" height="75%" width="100%"/>
<br/>
</p>

<p>With your chosen user credentials, log back into the Windows 10 client.
<br><img src="https://github.com/user-attachments/assets/0e24b4d7-23e4-4b38-9570-43b08c7fae09" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

<p>Once you're logged in, you can right-click the Windows icon > Settings > Accounts to confirm you're logged in as a user now.
<br><img src="https://github.com/user-attachments/assets/01ccc032-ef20-4fd3-b423-e6037af84790" height="75%" width="100%"/>
<br/>
</p>

Congrats! This skips the hassle of creating several users at a time, and lets you focus more on user management.








