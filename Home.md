# Skyward Student Import - Automating Account Creation from WSIPC to Active Directory and Beyond
## A home-grown solution by Matthew w. Ross (mwross@napavineschools.org)

**NOTE: This documentation is not complete. It is a work in progress!**

# Introduction

One of the most tedious yet important duties in the Technology Department of any school is user creation and management. Students enter and leave a school district on a seamingly regular basis and in today’s learning environment, an online identity is crucial.

Before any kind of optimization, the creation and management of users is a very manual process. Beyond the issues of timeliness of user creation, this manual method also is prone to human error. By automating, you can reduce the amount of tedious work, decrease the time it takes to create a student, and reduce overall mistakes.


## Why this solution?

For years I have been creating users manually. I have always wanted to do-away with the manual method, as I am both busy and lazy. I’m busy, which means I don’t always have time to actually do the user creation, and I am lazy because I know that there is an easier way to do it.

I look at it like this: If necessity is the mother of invention, laziness must be the father. What I mean by this is not that we should be lazy, but rather the desire to do less work (which could be seen as laziness) also encourages innovation.

So, I went out looking for a solution to create users automatically. I knew of several solutions that were designed to to this… and they were all various prices from “spendy” to “very expensive.” As we have a very limited budget, I decided to see if I could perform the same steps with the tools and skills I had available to me.


## Disclaimer

I take no responsibility for any lost data, deleted or disabled accounts, or any other undesired outcome of using this documentation and/or code. 

I do not consider myself an expert in Skyward, WSIPC, FileZilla, PowerShell, or any other product used in my examples.

USE AT YOUR OWN RISK.


## Licensing of this Documentation and Scripts

This documentation is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). The script is available with an MIT license.

This method importing the student data uses many different software products. It is my intention to use open-source products when possible, but some of these programs are not.

Windows Server, Azure AD Connect and Powershell are all Microsoft products, none of which are open source. But the nature of using Active Directory precludes the use of these products.

Skyward’s Student Management system is a product of Skyward, Inc. and is closed source.

Filezilla Server is free and open-source GPL2.


# Creating an Server

You will need a server in order for you to do all this work. In this scenario, this server is within our network, behind our firewall. It runs Windows Server 2016, and will perform the following functions:



* SFTP Server to receive the files sent to it from Skyward
* Scheduled running of the SkywardStudentImport.ps1 powershell script
* Google Cloud Directory Sync to configure the AD users in G Suite.
* Azure AD Connect to sync AD with Azure.

You will want your server to have a static IP so that you can forward ports through your firewall to this server. In our example, our server’s name is DataDirector.


## Secure FTP Server

We use FileZilla Server There may be better options. Install it as a service so it runs at all time. Ours was setup with a secure username/password, and a requirement for secure connections (Regular FTP not allowed).

Download and install the FileZilla Server from [https://filezilla-project.org/](https://filezilla-project.org/)


## Forwarding ports from your Firewall to your Server

Using your firewall’s port forward functions, you will want to forward ports through your firewall to your server.

We forward port 8021 to port 21 on DataDirector, and the range 8022 through 8031 to the same ports, also to DataDirector. These correspond with the settings in FileZilla Server’s configuration.


# Exporting the student data from Skyward

Create using the Export File Builder (WS\AD\SB\EX\EF\EF) and send it to your server.

Have it create the file with the following fields with the corresponding headers. These headers will be used by the script to gather the information. If the headers are correct, the order of the columns is not important:

Student Graduation Year - StuGradYr4

Other ID - OtherID

Student Last Name - StuLastName

Student First Name - StuFirstName

Student Full Name - StuFullName

Configure the file to send to your firewall’s hostname/IP and use the forwarded ports so it can reach your internal server. We have it automatically run each weekday at 2am.


# Updating Active Directory with PowerShell

Using the provided CSV, this script will enable, disable, and create users.

You can get the powershell on GitHub, here: [https://github.com/MWR-Napavine/SkywardStudentImport](https://github.com/MWR-Napavine/SkywardStudentImport) \


The script is commented with explanations of what the different parameters and how it works. But in the future, a more detailed documentation could be written here.


# Scheduling the scripts for nightly run

Using Microsoft’s Task Scheduler, have the script run on a nightly basis. We run our script each weekday at 2:15am.


# Additional Things you can do

Is there more you could do? Here’s a few examples...


## Google Cloud Directory Sync

Now that you have all your students created, you can schedule Google Cloud Directory Sync to create the same users in G Suite!


## Azure AD Sync

If you have your students in Office 365, you can use Azure AD Sync to have them created automatically!


## Push custom login and password information back to Skyward Custom Fields

Now that we have student's information, is it possible to fill out the Skyward Custom Fields with relevant information? *Future Project*
