## Accessing the server

First, you'll need an account on the server. Ask the system administrator to set up an account and give you FTP access. To access the server, you will need to either be on UT campus to be connected to the UT VPN.

You can get command-line access using ssh. From the Terminal (on macOS):

```bash
ssh [username]@neuro-survey.cns.utexas.edu
```

On macOS and linux systems (or Windows Subsystem for Linux), you can transfer files to and from the server using command-line programs such as scp and rsync. The scp program is easiest if you want to transfer one file or one directory. The rsync program can be used to sync files between two computers; for example, it's useful if you've collected more data and want to copy the new files to your computer without having to transfer everything again. The `-u` option in rsync will enable an update-only mode that will only send files that have been modified since the last sync.

You can also use a program like CyberDuck to access the server via FTP. You'll need to use SFTP (the secure version of FTP) and enter your username and password. The URL will be: `sftp://neuro-survey.cns.utexas.edu`.

## Serving files

Publicly accessible files are served from the `/var/www/html` directory. That directory has an `experimenters/$username` directory for every user. Make sure that any data you collect has permissions set so that "other" users cannot access it; otherwise, anyone online will be able to read those data.

## Accessing external file servers

SMB protocol access is supported by `samba-client`.

## Support

While the lab admin can make many changes on the server, some support (such as server downtime) may require contacting UT IT services. Contact sysadmin@cns.utexas.edu.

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
