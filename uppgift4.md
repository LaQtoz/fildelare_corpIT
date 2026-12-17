## Start the NFS server and connect
On Windows, I started the server using Git Bash:

VBoxManage startvm "nfs_server_lab" --type headless

Then I connected to the server through SSH:

ssh jesper@192.168.0.187

------------------------------------------------------------------------------------------------

## Install Samba
On the Linux server, I installed Samba and its client utilities:

sudo dnf install -y samba samba-client

------------------------------------------------------------------------------------------------

## Configure the Samba share
I opened the Samba configuration file:

sudo nano /etc/samba/smb.conf

At the bottom of the file, I added:

[shared]
    path = /srv/nfs/share
    browseable = yes
    read only = no
    valid users = jesper
    create mask = 0664
    directory mask = 2775

This configuration tells Samba to:

Share the existing NFS folder /srv/nfs/share.

Allow Windows to browse the shared folder.

Allow reading and writing.

Only allow the Samba user jesper to connect.

------------------------------------------------------------------------------------------------

## Create a Samba password
I added a Samba password for the user jesper:

sudo smbpasswd -a jesper

This password is used when connecting from Windows.

------------------------------------------------------------------------------------------------

## Start Samba and configure the firewall
I enabled and started the Samba service:

sudo systemctl enable --now smb

I also allowed Samba through the server firewall:

sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload

------------------------------------------------------------------------------------------------

## Configure SELinux
When I first connected from Windows, I could open the shared folder but could not create files.

I discovered that SELinux was blocking access because the folder had the wrong security context.

First, I added a persistent SELinux rule:

sudo semanage fcontext -a -t samba_share_t '/srv/nfs/share(/.*)?'

Then I applied the new context:

sudo restorecon -Rv /srv/nfs/share

I checked the result with:

ls -Zd /srv/nfs/share

The folder now had the samba_share_t context, which allows Samba to access it.

------------------------------------------------------------------------------------------------

## Connect from Windows
On my Windows computer, I opened File Explorer and entered:

\\192.168.0.187\shared

I logged in using:

Username: jesper

Password: The password I created with smbpasswd.

------------------------------------------------------------------------------------------------

## Test the file sharing
I created a text file in the shared folder from Windows.

I then checked that the file was visible on the Linux server:

cat /srv/nfs/share/hello-from-windows.txt

Finally, I connected to Linux Client 1 and checked the same file:

cat /mnt/nfs/share/hello-from-windows.txt

The file was visible from Windows, the NFS server and Linux Client 1.

------------------------------------------------------------------------------------------------

Result: I successfully configured Samba so that my Windows computer could read and write files in the same shared folder used by my Linux machines. This means Windows and Linux can access the same files through Samba and NFS.