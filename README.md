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

- <b>Create a new group named "Domain Admins" and "Domain Users" in Active Directory</b>
- <b>At least one User account created apart of the "Domain Users" group in Active Directory</b>

<h2 align="center">Creating file sharing folders</h2>

<p>Access your Windows Server client and create four folders on your \C: drive, "accounting, no-access, read-access, and read-write-access". This will help us remember what permissions to give each folder for file sharing over the network. Then, open the folder properties > Sharing and click "Share" to provision access. Give the Domain Users read and write permissions to "read-write-access", read access to "read-access", and Domain Admins read and write access to "no-access". You can leave "accounting" alone for now.
<br><img src="https://github.com/user-attachments/assets/742625d6-3657-45c3-b1ec-c75c1a911177" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/ba7199b5-9f44-4c4c-83bb-98ffcc94480c" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/b93c9619-db38-4101-909d-505971aca50d" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/df359e6d-af7b-4479-8f67-d86674166b17" height="75%" width="100%"/>
<img src="https://github.com/user-attachments/assets/8c3ce34e-1b9a-468a-9b43-b9fabe843e51" height="75%" width="100%"/>
<br/>
</p>

<p>To test how our file sharing permissions are operating, login to your Windows 10 client as a user (pick one at random from your Active Directory) and open Windows Explorer > Network. You should be able to see your Windows Server VM name there, where you can then access the folders we created on the C: drive earlier. Attempt to access the "no-access" folder. Since we only gave read/write permissions for this folder to the "Domain Admins" group and "Domain Users", a network error should appear preventing you from accessing the folder.
<br><img src="https://github.com/user-attachments/assets/8836a1b4-594c-437f-94a4-18516ca9efec" height="75%" width="100%"/>
<br/>
</p>

<p>Then, try to create a new .txt file in the "read-access" folder. Since we only provisioned the "Domain Users" group with read access, we can only view files, but not create or alter them as this particular user.
<br><img src="https://github.com/user-attachments/assets/19fbe237-835e-4d1e-ae6c-3aeffafd841b" height="75%" width="100%"/>
<br/>
</p>

<p>Create another group called "ACCOUNTANTS" in your Active Directory.
<br><img src="https://github.com/user-attachments/assets/3be8b010-7c7d-42fe-a824-c58e7dbc4983" height="75%" width="100%"/>
<br/>
</p>

<p>Access the "accounting" folder's properties from your Windows Server client and give the "ACCOUNTANTS" group read and write access to it.
<br><img src="https://github.com/user-attachments/assets/7660fcd7-83f1-481a-89e8-4b41ed3ec2d3" height="75%" width="100%"/>
<br/>
</p>

<p>Attempting to access this folder from a user account will not work since the user is only a part of the "Domain Users" group.
<br><img src="https://github.com/user-attachments/assets/4fccb356-d254-452e-ad00-53bedc00aa1a" height="75%" width="100%"/>
<br/>
</p>

<p>Return to Active Directory and access the account properties of the user you've been logging into the Windows 10 client with. Then, add this user to the "ACCOUNTANTS" group. Make sure to sign out of this user account on your Windows 10 client after these changes are made.
<br><img src="https://github.com/user-attachments/assets/dd89ba8c-77fe-4806-a9c5-fee046016ab0" height="75%" width="100%"/>
<br/>
</p>

<p>Lastly, log back into your Windows 10 client as the same user again and attempt to access the "accounting" folder on the network, and try to create a new .txt file in it. You'll notice that you're able to freely access the folder now (read), and create/edit files within it (write)!
<br><img src="https://github.com/user-attachments/assets/878c48d3-1ddc-4b23-8d88-f83dcf229e2d" height="75%" width="100%"/>
<br/>
</p>

Hope this helps! This is a big step in understanding how user management operates, and can help you identify common end-user accounting issues when accessing files shared over a network.








