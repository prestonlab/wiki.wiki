## Creating a new user

This requires root access. Get the user's TACC ID, which you will use as their `$newuser` ID. 
Then SSH in as root, or use su to switch to root.

```bash
useradd -m -g users -G experimenters $newuser
mkdir /var/www/html/experimenters/$newuser
chown -R $newuser /var/www/html/experimenters/$newuser
echo $newuser >> /etc/vsftpd/user_list
```

Sign into UT Stache and create a new entry. Call it something like 
`Lab server $newuser`. In the description, put 
`Login information for $newuser on neuro-survey.cns.utexas.edu`. Use
the password generator to create a random password.

On the server:

```bash
passwd $newuser
```

Then enter the password. SSH in as that user to make sure everything is working.
Finally, give the user access to the password on Stache and let them know the 
account is ready.
