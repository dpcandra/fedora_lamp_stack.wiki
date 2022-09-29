Welcome to the fedoralamp wiki!

Follow This step to able to install LAMP stack for development purposes on Fedora Linux

1. **Disable SElinux Firewall**
if SeLinux enable you want able to open project from another computer or downloaded project
open file /etc/selinux/config with text editor
find `SELINUX=enforcing` and change to `SELINUX=disabled`
 