### Setting Chroot Jail 
Install `debootstrap`

`sudo apt-get install debootstrap`

Install `schroot`

`sudo apt-get install schroot`

Create directory for chroot (for me `/var/chroot`)

`sudo mkdir /var/chroot`

Setting schroot conf file for our new chroot 

`vi /etc/schroot/schroot.conf`

Select release for chroot and add setting to this file. Something like this: (for mew `xenial`)

```angular2html
[xenial]
description=Ubuntu Xenial
location=/var/chroot
priority=3
users=your_username
groups=sbuild
root-groups=root
```

Download selected release for our jail dir. We also should select arch and mirror 

`sudo debootstrap --variant=buildd --arch amd64 xenial /var/chroot/ http://mirror.yandex.ru/ubuntu/rl.com/ubuntu/`







mount -t proc none /proc