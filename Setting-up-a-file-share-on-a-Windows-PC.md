**This page summarizes how to use a shared folder on a Windows PC as the archive destination for TeslaUSB.<br>
The screenshots here show a Windows 10 PC, but similar steps likely apply to other Windows versions.**

***

<details>
<summary>Optional first step: create a new Windows user that has access to the folder. Expand this section to see how.</summary>
<p>
<p>
If you use your main Windows login user to access the shared folder you'll be creating, be aware that the password for that user will need to be specified in the TeslaUSB config file, so anyone with access to the TeslaUSB device will have access to those login credentials. Also note that if your main Windows login is a Microsoft account (as opposed to a local account), then you need to use your actual Microsoft username (i.e. what you'd use to log in to the Microsoft website, not the name you see when you to log in to the PC) and your actual account login password (not the login PIN you may have set up to log in to your PC).

To create a new local Windows user, go into the Settings, then select Accounts, then go to "Family & other users":

![userdialog](https://github.com/user-attachments/assets/8c06bb4e-1a2e-4400-b6f2-40b5785a731a)

Select "Add someone else to this PC", which opens this dialog:

![userdialog2](https://github.com/user-attachments/assets/0877b606-8c9f-42bd-a3bc-98e27beff9d4)

Select "I don't have this person's sign-in information", and then "Add a user without a Microsoft account":

![userdialog3](https://github.com/user-attachments/assets/6306db10-0cc9-4baf-9a73-491729e91b08)

You should get this dialog where you can enter a username and password for the new user:

![userdialog4](https://github.com/user-attachments/assets/3cac67af-bb51-4d01-971c-72d1afe3d761)

In this example, I chose username "TeslaBackup".
</details>

***

Create a new folder on the PC somewhere.
Here, a folder named "Tesla" was created on the desktop:

![teslafolderondesktop](https://github.com/user-attachments/assets/f9ca889e-c3a0-43c1-8523-87d8696c3cff)

Next, right-click on the folder and select "Properties", then go to the "Sharing" tab:

![sharingproperties](https://github.com/user-attachments/assets/aa277aa9-f5df-49ed-b5da-c5307551431c)

In the sharing tab, click the "Share" button to configure which users will have access to the shared folder:

![sharingdialog2](https://github.com/user-attachments/assets/adb65dd6-85c0-4f71-b4e7-d789d5eb9667)

Select the user you want to have access by selecting the user from the dropdown and then clicking the "Add" button to add the user to the list of users that have access to this folder.

> [!NOTE]
> Be sure to give the user Read/Write access to the folder.

Apply the settings. The "Sharing" tab in the folder properties dialog should now look something like this:

![sharingproperties2](https://github.com/user-attachments/assets/8ebc1920-8c72-4931-a2b5-62d6fc050ab4)

Enter the share info into the cifs section of the TeslaUSB config file:

![configfile](https://github.com/user-attachments/assets/09d8262a-6d09-42ef-ba35-69c013236d63)

> [!NOTE]
> In the example above, the hostname is "DESKTOP-NK8UF04" in the Windows share dialog, but "desktop-nk8uf04.local" in the config file. If your PC has a fixed IP address you can also specify its IP address instead of the host name.

> [!NOTE]
> The share path is specified using forward slashes (/) in the config file, not back slashes (\\) like in Windows.