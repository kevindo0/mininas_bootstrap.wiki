此配置的关键点是：

1. map的guest account必须是一个系统帐号，但是未加入smb的用户数据库；否则用户可以直接用该帐号登录，world-rw-without-guest的配置无法阻止该帐号具有ro权限；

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

  map to guest = Bad User
  security = user
  guest account = nobody
  browseable = yes

[homes]
  comment = Home Directory
  browseable = no
  read only = no
  create mask = 0775
  directory mask = 0775
  valid users = %S

[world-rw-with-guest]
  comment = nothing
  path = /mnt/winsun/smbshare000
  available = yes
  force user = admin
  force group = smbshare000

  guest ok = yes
  write list = +smbshareuser nobody

[world-rw-without-guest]
  comment = nothing
  path = /mnt/winsun/smbshare001
  available = yes
  force user = admin
  force group = smbshare001

  guest ok = no
  write list = +smbshareuser

[group-rw-other-ro-with-guest]
  comment = nothing
  path = /mnt/winsun/smbshare002
  available = yes
  force user = admin
  force group = smbshare002

  guest ok = yes
  write list = +smbshare002

[group-rw-other-ro-without-guest]
  comment = nothing
  path = /mnt/winsun/smbshare003
  available = yes
  force user = admin
  force group = smbshare003

  guest ok = no
  write list = +smbshare003 
  
[group-rw-group-ro]
  comment = nothing
  path = /mnt/winsun/smbshare004
  available = yes
  force user = admin
  force group = smbshare004

  write list = +smbshare004
  valid users = +smbshare004 +smbshare004ro
```