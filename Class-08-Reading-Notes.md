# **Windows Registry Demystified**


***
Windows Regsitry is a collection of databases.  There are Registry entries that are global in nature, meaning that they affect all users on a computer or the computer itself as a whole, and there are localized entries that are specific to each user of a computer. This is because the Registry stores configuration settings for applications and programs.

The files associated with the Registry itself are stored on your computer in the System32\Config folder on your hard drive, however they cannot be edited.  There are also user specific .dat files store in the C:\Windows\Users\*name* directories that stre user specific settings. These also cannot be edited directly.

These are the files that Windows reads to call up settings and configurations every time a user logs in to a computer. When you change settings in a program or application, those changes are logged in the registry. When you sign out/log off/shut down the system, these settings are saved to the hard disk via the files mentioned above. 

The registry contains folder-like “keys” and “values” inside those keys that can contain numbers, text, or other data. The registry is made up of multiple groups of keys and values like HKEY_CURRENT_USER and HKEY_LOCAL_MACHINE. These groups are called “hives” because of one of the original developers of Windows NT hated bees. (Cited from [source text ](https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/))

3rd party developers can choose for their programs to bypass storing the Registry. However, Windows makes extensive use of the Registry for centralizing configuration settings.


***

Takeaways:
Registry is extremely powerful and can be used to make a personalized experience for the user, but it can also be used to potentially run malicious programs, and to control virtually any element of the OS, which makes it extremely attractive to a threat actor.

The fun thing about the Registry is that you can learn how to edit it to customize your GUI, Applications you use, and Programs you run to make for a more personalized and user-specific experience.