Password Hardening and SSH


Change logon Banner
Edit the /etc/issue.net file to have the desired logon banner you want. If you want the message displayed on SSH connections you must also edit /etc/ssh/sshd_config and change the value of Banner to be /etc/issue.net

Important: Dont put sensitive information in the banner. Dont put hostname, server version, os version. Just explain what will be captured. 

Eample logon Banner: 

Note: For changes to take affect you must reload SSH using /etc/init.d/ssh reload

Configuring Password Complexity
First you must ensure the following software is downloaded on the system:
• libpam-pwquality 
• cracklib-runtime

Important: Before editing anything with plugable authentication module (pam) make sure to make a backup. You can do this by copying /etc/pam.d/common-password.

Navigate to /etc/pam.d/common-password to adjust settings. Some examples are as follows (use \ for new line since word wrap isnt enabled.):
• minlen=8  #minimum length
• maxrepeat=3 #How many letter can be connsitently used. 
• ucredit=-1 #One uppercase character required.
• lcredit=-1 # One lowercase character required.
• dcredit=-1 # One number required.
• ocredit=-1 # One special character required. 
• gecoscheck=-1 #Looks at password file and ensures there is nothing that allows the user to use /home or username as password. 
• reject_username #Can not use username in password
• enforce_for_root #enforces password policies for root.
You can check /var/log/auth.log for errors if you mess up config

Configuring Account Lockouts
Important: Backup /etc/pam.d/common-auth before continuing.
Create a section in /etc/pam.d/common-auth for Pam Tally. Make settings auth required so the module has to be successful before it looks at other modules. Make sure its before other modules.
Settings to put in the file:
• onerr=fail #Drops on error
• deny=5 #Locks after 5 failed attempts 
• unlock_time=600 #Time before account unlocks (seconds).
• audit #creates audit trail in /var/log/auth.log
Example:


Pam Tally Commands:
• pam_tally2 -u duane #Get log of failed logons. 
• pam_tally2 -u duane --reset # resets failures to zero (unlocks the account).
• pam_tally2 -h #Get help with tally

TCP Wrapers with SSH
To enable tcp wrapers you need to edit /etc/hosts.allow. It is very important to know what programs are using tcp wrapers or you may drop connections and disable network connections. 

Example config:
sshd: 192.168.1.2 192.168.100. 10.237.237.
Notes: On this config the first ip can connect, the second two are networks that can connect. Can be read as 192.168.100.0/24 or 10.237.237.0/24. I should change the last one to be my specific IP but Im not sure if its my VPN IP or if its my container IP. If you need to do IPv6 you can do [::1] or the IP you desire. If you want to do a subnet you can do [::6]/12 or whatever subnet you want.

IMPORTANT: DO HOST.ALLOW FIRST! This will prevent you from kicking yourself out.
Once you configure host.allow you need to configure /etc/host.deny. 
Example Config:
ALL : ALL
Notes: This is the default and will drop all services with TCP wrapers. Paranoid instead of ALL for the second option will do a reverse look up of the IP and see what domain it is comming from and deny if the domain doesnt match it will drop the connect. Only really for high risk systems. 

Trouble shooting: 
Search /var/log/auth.log for the following errors to trouble shoot issues. 
• “tally” to find logs related to tally and failed logons.
• "broken" to find missconfigured config errors. 
• "refused connect from" to find TCP wraper based entries. 
• egrep -i “tally|broken|refused connect from” /var/log/auth.log