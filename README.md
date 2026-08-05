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

From the installation files. Go through the setup wizard to finish setting up and installing the VC_redist.x86.exe. 

<img width="490"  alt="000" src="https://github.com/user-attachments/assets/d6074a8d-794e-4228-8c7f-619ba594cc01" />


 From the "osTicket-Installation-Files" folder, install MySQL 5.5.62

 Typical Setup 

<h4h> Launch Configuration Wizard (after install)h4h>

 Standard Configuration
 Username: Root
 Password: root

<img width="491"  alt="www" src="https://github.com/user-attachments/assets/1abdce49-2e6f-47bf-9ded-92e05fe3c868" />

<img width="491" alt="123" src="https://github.com/user-attachments/assets/a1a9a201-6711-4e4c-9d40-6fee787ec51b" />

<img width="491" alt="233b" src="https://github.com/user-attachments/assets/580ab578-78e6-4b13-8668-8aaf27f30bfc" />


<h4h>Open IIS as an admin,h4h>

<img width="600" alt="236" src="https://github.com/user-attachments/assets/d18b9ebc-24a0-4c2b-9b11-51b1dc2acb1e" />

Register PHP from within IIS (PHP Manager)

<img width="600" alt="PHPP" src="https://github.com/user-attachments/assets/dd61d78a-2db0-4ee9-a570-850904a5c84a" />

<img width="539" alt="NOW" src="https://github.com/user-attachments/assets/96e61eab-a0fb-471f-9b16-5cddf56b7222" />

<img width="600" alt="AAA" src="https://github.com/user-attachments/assets/12075a86-6889-47fa-997a-d78e0f970921" />


<h4h>Reload IIS (Open IIS, Stop and Start the server)

<img width="600"  alt="543" src="https://github.com/user-attachments/assets/cf88e0e0-f26b-4761-a0c0-979f123532ce" />


<h4hInstall osTicket<h4h>

 From the "osTicket- Installationn-Files" folder, unzip "osTicket and copy the "upload" into "c:\inetpub\wwwroot"
 Within "c\inetpub\wwwroot", Rename "upload " to "osTicket"


<img width="600"  alt="UPLOAD" src="https://github.com/user-attachments/assets/483581a2-2184-4abf-9074-6e74f453715b" />

<img width="600" alt="root" src="https://github.com/user-attachments/assets/c57d67f4-5b8b-4c42-9a99-132a5e03760d" />



Reload IIS (Open IIS, Stop and Start the server)


  <img src="https://i.imgur.com/kLp12g1.png" height="80%" width="80%" alt="Disk Sanitization Steps"/>

Go to sites -Default -osTicket

   On the right click Select *Browse 80"

   <img width="600" alt="huh" src="https://github.com/user-attachments/assets/7187bdfd-daf3-4279-b7ee-0c03621791cd" />

   <img width="600"  alt="333" src="https://github.com/user-attachments/assets/98df7350-9fc8-4b7a-9d9d-92d42c85530f" />

  
   Enable the disabled Extensions 

Go back to IIS, sites -> Default -> osTicket
Double-click PHP Manager
Click “Enable or disable an extension”
Enable: php_imap.dll
Enable: php_intl.dll
Enable: php_opcache.dll

<img width="600" alt="ennn" src="https://github.com/user-attachments/assets/1a8cae6d-5fc5-48d5-bb30-74af2d00526c" />

<img width="600" alt="ennn" src="https://github.com/user-attachments/assets/1a8cae6d-5fc5-48d5-bb30-74af2d00526c" />


<h2>Step 12- Rename ost-config.php <h2></h2>
In this step,a file on the harddrive that osTicket uses to make configurations will be renamed

<img width="597" height="489" alt="23333333" src="https://github.com/user-attachments/assets/12860e31-78f5-4c55-85bc-b0c2c47bc323" />

Retuen to C:/inetpub\wwww.root folder open osTicket folder.
<img width="956" height="562" alt="413" src="https://github.com/user-attachments/assets/05f7d32e-269c-4ca9-8820-10ff05516467" />

Inside the osTicket folder, I opened the include folder and found the ost-sampleconfig.php file. This file is required for the next part of the osTicket setup 

Rename the file from "ost-config.php
<h2>Step 13 - Assign permissions </h2>

<img width="794" height="681" alt="rrrrrr" src="https://github.com/user-attachments/assets/af9db4f4-4012-42f9-af62-b6b7d25ebaed" />

After renaming the file, I right-clicked ost-config.php and selected Properties. From there, I opened the Security tab and clicked Advanced to modify the file permissions needed for the osTicket installation. 

<img width="881" height="608" alt="dosss" src="https://github.com/user-attachments/assets/3070edf6-a303-4a48-bf50-d41a3b0f9fe7" />

In the Advanced Security Settings window, I clicked Disable inheritance, then selected Remove all inherited permissions from this object. This removed the existing permissions so I could configure the file with the permissions required for the osTicket installation. 

<img width="682" height="424" alt="everyon" src="https://github.com/user-attachments/assets/f2a2f03d-ffe4-402a-897f-25ff7564a1bd" />

After the existing permissions have been removed, click Add. In the Permission Entry for ost-config.php window, click Select a principal. This is where you'll choose the account that IIS uses to run PHP so osTicket has permission to access the configuration file. Then in the Select User or Group box type "Eveyone" check names then click ok

<img width="779" height="556" alt="uuu" src="https://github.com/user-attachments/assets/d401458f-e62e-4503-8991-0e783d240baa" />

Everyone now has full controll
 



<h2>Step 14 -Set up osTicket in web browser </h2>

<img width="770" height="666" alt="314" src="https://github.com/user-attachments/assets/dbbfbc4c-7584-4660-b292-1bce73e41021" />

Go back to osTicket on the boswer and select continue

<img width="581" height="644" alt="zzzzzz" src="https://github.com/user-attachments/assets/c8f312f8-dddd-4cbb-b51b-d7dafa57c5f5" />

The osTicket installation form is now ready to be completed. Enter your Help Desk Name, default email address, and create the administrator account that will be used to manage the help desk

<h2>Step 15 -  Install HeidiSQL </h2>
<img width="617" height="508" alt="hes" src="https://github.com/user-attachments/assets/793bcd67-ae81-495b-9167-9d97810926b9" />

The next step is to install HeidiSQL. This tool is used to connect to MySQL, create the osTicket database, and configure the database user and password before entering the database information into the osTicket installer. 

<img width="679" height="471" alt="tttt" src="https://github.com/user-attachments/assets/2b02e4e3-6497-4141-b5ad-b647a4a805e7" />
<img width="591" height="464" alt="set" src="https://github.com/user-attachments/assets/27e3eb8b-4127-449a-9e8d-b6e5eba64c99" />

Make sure Launch HeidSQL is checked.After installing HeidSQL, click "New" and enter in the username and password "root"


<img width="746" height="609" alt="data" src="https://github.com/user-attachments/assets/437f0233-b786-44ce-95ad-81a0c955f5b2" />

Once I connected to the database, I right-clicked Unnamed, selected Create new, and clicked Database. I then created a new database that would be used during the osTicket installation. 

 <img width="330" height="290" alt="---" src="https://github.com/user-attachments/assets/208c5090-2b3c-4c5a-917e-13b924822958" />

 Name the database

<h2>Step 16 - Complete Installation </h2>

 <img width="413" height="342" alt="3456789" src="https://github.com/user-attachments/assets/991cde4e-2d55-44ab-80a1-a11c20cfb16b" />

 After creating the database, I returned to the osTicket installer and entered the database name, username, and password that I had configured in HeidiSQL. Once I verified the information was correct, I clicked "Install Now" to begin the osTicket installation. 

 <img width="859" height="620" alt="ttic" src="https://github.com/user-attachments/assets/21b88356-f3d4-42dd-a0f7-6457ce620c82" />

<img width="418" height="336" alt="rrrr23" src="https://github.com/user-attachments/assets/0de583d2-1b65-4411-95a7-d6a001e12dd4" />

osTicket has succesfully been installed





 







	














