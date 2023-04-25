# Table of Contents

[What is KeePass?](#what-is-keepass)  
[Creating a new database](#creating-a-new-database)  
[Creating a new entry](#creating-a-new-entry)  
[Generating a random password](#generating-a-random-password)  
[Logging into a website or an application](#logging-into-a-website-or-an-application)  
[Main shortcuts](#main-shortcuts) 

***

# What is KeePass?

KeePass is a password vault, i.e. a software program used to store many passwords. 
In other words, you don't need to remember all your passwords to log into your favorite websites and software applications.
KeePass does it for you!

In KeePass, you can:
* generate strong random passwords
* organize your password entries in databases
* manage, import, and export your databases

##  The user interface

![Overview of the KeePass user interface](https://github.com/Ludovic-Dejonghe/Documentation_samples/blob/5df87d37a2c8224a7d8cb1d80f9c8aa2a60d262a/keepass_ui_overview.png)

The user interface consists of the following main elements:
1. Access all functions from the menu.
2. Quickly access the main functions like creating a database or adding a new entry.
3. Quickly access an entry from the search bar.
4. View and manage your database folder structure.
5. View and edit entry details.

***

# Creating a new database
In KeePass, password entries are stored in databases. To create a new, empty database, take the following steps.

## Prerequisites
There are no prerequisites for this task.

## Steps
1. In the menu, click **File** > **New**.
2. Save your database.
3. Enter a master password.
4. Enter a name and a description for your database.
5. Click **OK**.
> **Emergency sheet**  
  It is important that you remember the master password as there is no way to recover it if you forget it. Click **Print** to generate an emergency sheet that you can fill out with the database information. Print it or store the file on a data storage device.

## Result
Your database is ready. You can now create and store entries.

***

# Creating a new entry

An entry contains all credentials you need to log into a website or a software application.

## Prerequisites

Before you create an entry, you must create a database.

## Steps
1. In the main menu, click **Entry** > **Add Entry**.
2. Enter a title.
3. Enter a user name.
> A password has been automatically generated. You can overwrite it with a password of your choice or [generate a random password  ](#generating-a-random-password).
4. Click **OK** to confirm.

## Result

Your new entry is ready. You can now use the credentials stored in the entry to log into the corresponding application or website.

***

# Generating a random password

## Summary

When you create a new entry, a password is automatically generated. You can replace it with a password of your choice or generate a new random password.

To generate a random password, take the following steps.

## Steps

1. In the **Edit Entry** dialog, click **Generate a password** > **Open Password Generator**.

![Access the Password Generator from the Edit Entry dialog](https://github.com/Ludovic-Dejonghe/Documentation_samples/blob/132cc4ca76d2b76dcec7bb7d744ffea423e87846/edit_entry_generate_password.png)


2. In the **Password Generator Options** dialog, set the password length and select the character types you want to include in your password.

![Options for generating a password from a character set](https://github.com/Ludovic-Dejonghe/Documentation_samples/blob/51c9eb84e3a4729ef3bfa31d91115abf86d9c102/password_generator_options_highlight.png)


3. Click **OK**.

## Result

You have created a new customized random password.

***
# Logging into a website or an application

## Summary

Once you have stored credentials in an entry, you can use them to log into the corresponding website or a software application. To do so, take the following steps.

## Prerequisites

* Open the login page of a website or application.
* In KeePass, open the database containing the entry for this website or application.

## Steps
1. In KeePass, right-click the entry and click **Copy User Name**.
2. Paste the user name into the login page of the application (Ctrl + V).
3. In KeePass, right-click the entry and click **Copy Password**.
4.  Paste the password into the login page of the application (Ctrl + V).

## Result

You are now logged into the website or application.

***

# Main shortcuts
| Action | Shortcut |
--- | ---
| New database | Ctrl + Shift + N |
| Open database | Ctrl + O |
| Save database | Ctrl + S |
| Save database as | Ctrl + Shift + S |
| Close database | Ctrl + W |
| Lock database | Ctrl + L |
| New entry| Ctrl + N |
| Edit entry | Ctrl + E |
| Delete entry | Del |
| Copy username | Ctrl + B |
| Copy password | Ctrl + C |