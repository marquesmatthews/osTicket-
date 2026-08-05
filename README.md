<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />


- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>List of Prerequisites</h2>

- Microsoft Azure
- Virtual Machine
- osTicket Files

  
<h2>Installation Steps</h2>

<p>
Create a Windows Machine by searching for Virtual Machine and as you create the virtual Machine ,Create the resource Group. Click to Create New to name the Resource Group 'osTicket' and build the virtual Machine like this.
<img width="600"  alt="Screenshot 2026-08-04 165354" src="https://github.com/user-attachments/assets/ee6f77dc-7916-440e-8fb2-6dca79e42c1d" />
<img width="600" alt="Screenshot 2026-08-04 171510" src="https://github.com/user-attachments/assets/812b32f6-b4a9-4aa3-9263-031ebd23f9ef" />
<img width="600" alt="Screenshot 2026-08-04 171747" src="https://github.com/user-attachments/assets/c077ff80-02a3-4d5f-b652-1ef6d8b7df8c" />

Be sure to check the to the box at the bottom 'I confirm I have an eligible Windows 10/11 license with multi-tenant hosting rights' or it wont let you make the VM

Now we need to connect to our VM with Remote Desktop using the VM's public IP address.

<img width="600" alt="Screenshot 2026-08-04 173817" src="https://github.com/user-attachments/assets/c0a1f9b6-b1ae-4fbc-bc0b-ecddff5171cf" />

To connect to the virtual machine, open Remote Desktop and open the application. Copy the virtual machine public IP address, paste it into the computer field, then click Connect to establish the remote session.

<img width="397"  alt="Screenshot 2026-08-04 174407" src="https://github.com/user-attachments/assets/b3c6a169-9142-41b6-9858-d3030d0082ae" />

Once you connected and inside the Vm, we want to go to our control panel. From the control panel let's open up programs. Select, turn Windows features on and off

<img width="600"  alt="45" src="https://github.com/user-attachments/assets/abefea23-a4e2-4ab9-b148-6e44c014d573" />

<img width="600" alt="67" src="https://github.com/user-attachments/assets/05efa235-f1ef-4e8a-8a1a-13fe6eb73d45" />

Install & Enable IIS (Internet Information Services) in Windows with CGI and common HTTP Features

<img width="394" alt="ques" src="https://github.com/user-attachments/assets/63d6902d-7208-4b92-851b-fc58e8ce957f" />

<img width="401" height="364" alt="quem" src="https://github.com/user-attachments/assets/16ec623a-903e-4b5a-95fa-d0ee88c72f61" />

Now that IIS is enabled, from the installation Files, download and install PHP Manager for IIS. Go through the install wizard and complete the install.

<img width="486"  alt="Annotation 2026-07-23 015906" src="https://github.com/user-attachments/assets/6779e8f8-9902-4474-a6cf-c3de27380f09" />

Next from the installation Files, download and install the Rewrite Module.

<img width="496" alt="ppppp" src="https://github.com/user-attachments/assets/bd8d7688-ef9a-43c5-8b70-073a05a55101" />

Once we have downloaded and extracted the zip file into the PHP folder on the C drive, download and install the VC_redist.x86.exe from the installation files. Go through the setup wizard to finish setting up and installing the VC_redist.x86.exe. 

<img width="490"  alt="000" src="https://github.com/user-attachments/assets/d6074a8d-794e-4228-8c7f-619ba594cc01" />



Download and install MySQL 5.5.62






	














