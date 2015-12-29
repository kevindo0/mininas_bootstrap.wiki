有两个组：smbshare000, smbshare000ro

有四个用户：admin, gauguin, vangogh, davinci

admin是smbshare000和smbshare000ro组成员
gauguin是smbshare000组成员
vangogh是smbshare000ro组成员
davinci不是上述两个组的成员

所有用户都是samba用户

```
root@winsuntech:/# getent group smbshare000
smbshare000:x:10000:admin,gauguin
root@winsuntech:/# getent group smbshare000ro
smbshare000ro:x:11000:admin,vangogh
root@winsuntech:/# pdbedit -L
admin:1000:
gauguin:1002:
davinci:1004:
root:0:root
vangogh:1003:
```

```
[global]
  workgroup = WORKGROUP
  netbios name = LEWIS
  server string = %h server (Samba, Ubuntu)
  dns proxy = no
  log file = /var/log/samba/log.%m
  max log size = 1000
  syslog = 0
  panic action = /usr/share/samba/panic-action %d
  server role = standalone server

  passdb backend = tdbsam
  obey pam restrictions = yes
  unix password sync = yes
  passwd program = /usr/bin/passwd %u
  passwd chat = *Enter\snew\s*\spassword:* %n\n *Retype\snew\s*\spassword:* %n\n *password\supdated\ssuccessfully* .
  pam password change = yes

  # usershare allow guests = yes
  # public = yes
  map to guest = Bad User
  security = user
  guest account = smb_guest

[homes]
  comment = Home Directory
  browseable = no
  read only = no
  create mask = 0775
  directory mask = 0775
  valid users = %S

[test]
  comment = nothing
  path = /mnt/winsun/smbshare000
  available = yes
  ready only = no
#  guest ok = no
  force user = admin
  force group = smbshare000
  write list = +smbshare000
  valid users = +smbshare000 +smbshare000ro
```