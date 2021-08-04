Welcome to the 2613_2021s wiki!

```
sudo apt update && sudo apt upgrade -y
sudo dpkg --configure -a
sudo apt update && sudo apt upgrade -y
sudo apt install sshfs
sudo apt-get install -y gtkwave

```

Now, connect the drive
```
ssh-keygen -t rsa -b 4096 -C "lbai@ece-000.eng.temple.edu"
ssh-copy-id lbai@ece-000.eng.temple.edu
```

```
mkdir 2613_2021s
sshfs lbai@ece-000.eng.temple.edu:/home/lbai/environment/2613_2021s /home/ubuntu/environment/2613_2021s
```

reference:
1. https://linuxize.com/post/how-to-use-sshfs-to-mount-remote-directories-over-ssh/
2. https://linuxize.com/post/how-to-setup-passwordless-ssh-login/