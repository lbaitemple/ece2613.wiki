Welcome to the 2613_2021s wiki!

```
sudo apt update && sudo apt upgrade -y
rm -rf var/lib/dpkg/lock*
sudo dpkg --configure -a
sudo apt update && sudo apt upgrade -y
sudo apt install sshfs gtkwave -y

```

Now, connect the drive
```
ssh-keygen -t rsa -b 4096 -C "lbai_student@ece-000.eng.temple.edu"
ssh-copy-id lbai_student@ece-000.eng.temple.edu
```

```
mkdir ece2613
echo "sshfs lbai_student@ece-000.eng.temple.edu:/home/lbai_student/environment/ece2613 /home/ubuntu/environment/ece2613" >> ~/.bashrc
```

reference:
1. https://linuxize.com/post/how-to-use-sshfs-to-mount-remote-directories-over-ssh/
2. https://linuxize.com/post/how-to-setup-passwordless-ssh-login/