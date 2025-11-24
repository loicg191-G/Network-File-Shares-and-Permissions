<h1>Network File Shares and Permissions</h1>
This tutorial shows how to create a new security group in Active Directory. It will also highlight how to share files and assign permissions to users/groups who belong to the same network.
<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Active Directory

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Creating a Security Group</h2>
<p>
<img width="1185" height="673" alt="image" src="https://github.com/user-attachments/assets/cbb1aadc-0750-4729-b7f7-6b1dca31dbf1" />
<p>
After accessing the domain controller with "Active Directory" installed, find the "Active Directory Users and Computers" program. From there, expand the section with the domain name, select the relevant group, then inside the group, righ-click. Navigate from "New" to "Group" and select it.
<p>
<img width="405" height="349" alt="image" src="https://github.com/user-attachments/assets/4a566f11-9ce7-4905-90c8-19e3b565863b" />
<p>
In the "New Object - Group" window, type the group's name and confirm by clicking "OK".
<p>
<img width="1186" height="674" alt="image" src="https://github.com/user-attachments/assets/7540fb12-e9e9-4f72-af82-1b5a7e810126" />
</p>
<p>
 The new security group ("ACCOUNTANTS" in this instance) will now be created. 
</p>
<br />

<h2>Adding a user/group and Assigning Permissions</h2>
<p>
<img width="978" height="667" alt="image" src="https://github.com/user-attachments/assets/24d4c5be-88d9-401a-9660-ef71b73d95c3" />
<p>
From the C Drive, found in "File Explorer", right click on the relevant folder ("accounting" in this example) and select "Properties".
<p>
<img width="335" height="447" alt="image" src="https://github.com/user-attachments/assets/a0325aa5-a458-4f54-85c9-260f26515326" />
<p>
Then, select "Sharing" and click "Share".
<p>
<img width="566" height="413" alt="image" src="https://github.com/user-attachments/assets/eda68516-60ff-48db-be3f-b7ce37fa4f37" />
</p>
<p>
From there, type the relevant user/group in the search bar and click "Add". At that point, a permission level ("Read" or "Read/Write") can be assigned to that specific user/group. When satisfied, select "Share" to confirm the changes. 
</p>
<br />
